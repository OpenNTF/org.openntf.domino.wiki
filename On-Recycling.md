[What about .recycle()?](http://youtube.googleapis.com/v/ha-uagjJQ9k&start=14&end=27&version=3&autoplay=1)

If you're reading this, you're probably asking yourself "self, how the heck can the OpenNTF.domino team recycle objects AFTER they have been garbage collected? That's unpossible!"

Well, give yourself a high-five, because you're right. Recycling the lotus.domino objects after they've been GC'ed isn't possible. Fortunately, the OpenNTF.domino API builds a wrapper object around every lotus.domino object. And we do have an opportunity to observe when those wrapper objects are GC'ed.

The key to the solution is a feature introduced in Java 1.2 called a PhantomReference. (cue dramatic music!) PhantomReferences are similar to WeakReferences, except that they are only put into their ReferenceQueue *after* garbage collection has occured. Unlike other references, .get() always returns null for a PhantomReference, because you should never be trying to get the object that's actually referred to.

What's useful about them, then? If the .get() always returns null, then there's nothing to process!

Well, they get useful when you extend them. If you extend a PhantomReference to hold other metadata about its refferant, THEN you can do all kinds of interesting things.

In the case of the OpenNTF.domino API, all wrapper objects are extended from org.openntf.domino.impl.Base. When you construct a Base, you pass it the lotus.domino object you're wrapping. At that time, it also creates a DominoReference, which is an extension of PhantomReference. The Reference is then added to a placeholder in the DominoReferenceQueue. This reference ALSO contains a field with the original lotus.domino object.

When the wrapper itself is GC'ed, the JVM moves the DominoReference object into the actual queue of the ReferenceQueue. Once it's there, it's returned by any call to .poll() on that queue. When the ReferenceQueue is polled, we find that any references therein have pointers to the original lotus.domino objects. Since we now KNOW that the wrapper object is no longer in use, because it was garbage collected, we can also be certain that the lotus.domino object it wrapped is no longer in use. And therefore it can be recycle()'d.

Ah, but we have to execute this recycle operation on the same thread as the original wrap of the object. Garbage Collection itself happens on a separate thread. So we have to make sure that when we poll the queue, we're looking at stuff in the same Java thread.

Okay, so to fail fast on this, we make the Queue itself ThreadLocal. So nothing is ever looking across Threads to discover lotus.domino objects that shouldn't be recycled.

But WHEN do we actually check the queue and recycle what's in it? It has to be on the same thread. But we also have a single class who's constructor is called every time we deal with a new lotus.domino object. So therefore we check the queue in the constructor of this class, and if there's anything sitting in it, we recycle it!

Does that slow down the creation of new wrapper objects? Absolutely. Is it worth it? In our experience, yes. The entire principle of garbage collection is occassional sacrifice of speed for automated memory management, and this API is no different. In practical reality, the cost is negligible, as draining a queue with even a few thousand objects in it results in imperceptable pauses.

If you'd read this far, and you're very familiar with the lotus.domino API, you're thinking of a great big "GOTCHA!" lurking in the background: that C++ handles to the same object are reused inside a thread. And right you are. So how do we deal with that?

Let's take an example. Let's say in one part of your code, you go to database foo.nsf, and you get a document by the noteid "1234." While processing that document, another part of your code also gets a document from foo.nsf, and it happens to have noteid "1234." Even though you have two entirely distinct Java objects, the underlying Session recognizes that they are the same object in the core API, and simply builds another reference to the same C++ handle.

But as it turns out, this handle is really just an identifier. In this case, it's a Java long. So you end up with two Java objects that both have the same id. And with a bit of reflection trickery, you can find out what this id is.

How does this help us in managing .recycle()? What we need to make sure is that if we get a Java Document with an id of 123L, and a completely different Java Document also with id 123L, we can't recycle one of them while the other is still in use. So to do this we keep a reference map, with the long as the key, and an AtomicInteger as the value which we increment each time we encapsulate an underlying lotus.domino object, and decrement each time we dispose of the PhantomReference to that encapsulation. When the counter reaches 0, then we know it's okay to .recycle() the lotus.domino object.

Most of the time, the counter never goes past 1. It's only when we are doing unusual patterns like iterating over a DocumentCollection and placing Documents that meet some criteria into a Map that we end up with multiple references to the same object. But that's not a problem for the M1 implementation. It handles the counter just fine.

In M1, where things tend to go wrong with auto-recycling is when you share Sessions across threads. If you do that, then if separate threads access the same underlying API object, they get the same C++ handle. So returning to our earlier example, if Thread 1 gets document 1234 from foo.nsf, and while it holds a reference to it, Thread 2 also gets document 1234 from foo.nsf, then they get the same handle. But now Thread 1 **can't** recycle the handle, even if there are no longer any references to it, because if it does, then Thread 2 will get the error "Object has been removed or recycled." Even worse, if Thread 1 is finished with the object, and then Thread 2 is finished with the object, Thread 2 can't recycle it either, because the handle must be released on the same thread where it was created. So Thread 1 has to wait for all other threads sharing the same Session to be finished with the handle and only then can it recycle it.

Automating this process isn't really conceptually difficult, but it is expensive. The Session has to maintain a synchronized Map of the handles, and all threads sharing that Session must be joined, and none of them can be allowed to finish until all other threads have had their references to those handles garbage collected. This slows down processes like DocumentIterators dramatically.

For the M1 release, support for multi-threaded auto-recycling with shared Sessions is fragile. The OpenNTF team recommends that if you do choose to create threads with shared Sessions, you avoid having them process the same databases concurrently. At the present time, the results are unpredictable. (And when it goes wrong, it crashes servers.)

Time permitting, we hope to create a shared Session ThreadPool manager that can better manage this style of development.
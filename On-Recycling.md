[What about .recycle()?](http://youtube.googleapis.com/v/ha-uagjJQ9k&start=14&end=27&version=3&autoplay=1)

If you're reading this, you're probably asking yourself "self, how the heck can the OpenNTF.domino team recycle objects AFTER they have been garbage collected? That's unpossible!"

Well, give yourself a high-five, because you're right. Recycling the lotus.domino objects after they've been GC'ed isn't possible. Fortunately, the OpenNTF.domino API builds a wrapper object around every lotus.domino object. And we do have an opportunity to observe when those wrapper objects are GC'ed.

The key to the solution is a feature introduced in Java 1.2 called a PhantomReference. (cue dramatic music!) PhantomReferences are similar to WeakReferences, except that they are only put into their ReferenceQueue *after* garbage collection has occured. Unlike other references, .get() always returns null for a PhantomReference, because you should never be trying to get the object that's actually referred to.

What's useful about them, then? If the .get() always returns null, then there's nothing to process!

Well, they get useful when you extend them. If you extend a PhantomReference to hold other metadata about it's refferant, THEN you can do all kinds of interesting things.

In the case of the OpenNTF.domino API, all wrapper objects are extended from org.openntf.domino.impl.Base. When you construct a Base, you pass it the lotus.domino object you're wrapping. At that time, it also creates a DominoReference, which is an extension of PhantomReference. The Reference is then added to a placeholder in the DominoReferenceQueue. This reference ALSO contains a field with the original lotus.domino object.

When the wrapper itself is GC'ed, the JVM moves the DominoReference object into the actual queue of the ReferenceQueue. Once it's there, it's returned by any call to .poll() on that queue. When the ReferenceQueue is polled, we find that any references therein have pointers to the original lotus.domino objects. Since we now KNOW that the wrapper object is no longer in use, because it was garbage collected, we can also be certain that the lotus.domino object it wrapped is no longer in use. And therefore it can be recycle()'d.

Ah, but we have to execute this recycle operation on the same thread as the original wrap of the object. Garbage Collection itself happens on a separate thread. So we have to make sure that when we poll the queue, we're looking at stuff in the same Java thread.

Okay, so to fail fast on this, we make the Queue itself ThreadLocal. So nothing is ever looking across Threads to discover lotus.domino objects that shouldn't be recycled.

But WHEN do we actually check the queue and recycle what's in it? It has to be on the same thread. But we also have a single class who's constructor is called every time we deal with a new lotus.domino object. So therefore we check the queue in the constructor of this class, and if there's anything sitting in it, we recycle it!

Does that slow down the creation of new wrapper objects? Absolutely. Is it worth it? In our experience, yes. The entire principle of garbage collection is occassional sacrifice of speed for automated memory management, and this API is no different. In practical reality, the cost is negligible, as draining a queue with even a few thousand objects in it results in imperceptable pauses.

If you'd read this far, and you're very familiar with the lotus.domino API, you're thinking of a great big "GOTCHA!" lurking in the background: that C++ handles to the same object are reused inside a thread. And right you are. We'll post another page soon detailing how that issue is taken care of with another reference layer.
# The Discrete Nature of a Profession

Jungyoon Lim. Variant Perception, Note 2.
December 2026.

Tasks are how we describe a job, but they aren't what a job is made of. A job is a stateful, multi-dimensional control problem, not a scalar bundle of independent tasks. The tasks look discrete because a job description reads like a list you can check off.

Say you are a research engineer at a lab. Your week reads like a list: fix the data loader (check), launch the training run (check), read the loss curve (check). Then the training loss drops faster than it should. Whether that is good news depends on what you changed in the loader on Monday. If your fix lets some examples repeat, the model may just be memorizing them. Nothing in that curve tells you so. You know to suspect it because you were the one who touched the loader. Hand the curve to someone else, and they get the plot but not the reason to doubt it.

Still, when most people model how artificial intelligence can automate professions, they imagine that a task cuts work by steps: first do this, then that. However, a profession cuts it by what is hidden. Everything inside shares one state, and the outside only sees what gets handed over, like that plot. These are two very different abstractions over the same work, and the majority has picked the first one to see how large language models will disrupt the future of work.

A profession is a module, in the sense David Parnas gave the word in 1972: a part defined by what it hides. A doctor's prescription is its interface. The pharmacist doesn't need to know how the doctor got there. The question is how much the abstraction leaks. At a shift change, the interface sits in the middle of someone's private state, so it breaks.

Moving a single piece means paying for the break, so I expect little to move for a while (yes, for quite a long time, the inertia is real too), and then a large, connected piece to move at once, around whoever still has to sign for it. I'd change my mind if companies hand jobs over one small piece at a time and it keeps working. The move will be sudden inside a company and look gradual from outside. The work itself is continuous, but the change is discrete.
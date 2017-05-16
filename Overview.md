# Philosophy and Technical Overview
This page discusses, at a high level, what IBMiMake brings to the development process.  Source control is a key player, so it is discussed, too.

## The classic IBM i development model
Historically, development on the IBM i looked a lot like this:  source code was stored in one or more source physical files in one or more libraries, edited in place with SEU or RDi, and manually compiled.  If a change management package was used, it handled the checking in and out of source code among a hierarchical set of libraries, ranging in purpose from development to QA to production.  Code was compiled manually on a per-object basis, unless a custom CL program was written to compile an entire project, or unless the change management software handled things.

When work began on a new version of the product, the existing source files would be duplicated to a new set of libraries.  Code fixes made to previous versions would often be manually copied to the newer versions.

It all worked, but it was sometimes a little cumbersome, good tools were often lacking, and the change management software could be expensive.

## What problems does IBMiMake try to solve
_This section is too story-like.  Maybe remove the history and make it more factual and about what it does for the user_  
The original authors of IBMiMake employed a development model much like the one just described.  At some point, their third-party source control product was end-of-lifed while still containing several unfixed bugs, with no available upgrade path.  This caused no small amount of development pain, and lessons were learned.  After that, they decided to stick to in-house and open source technologies.

The goal was to replace the discontinued, proprietary source control and build system with something modern, industry-standard, and affordable.  It was decided to use Git for source control and GNU Make for building objects.

## Git and the modern distributed development model


## Modern source control with IBM i code


## Building with Make
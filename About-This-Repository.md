# Writing a Kernel based on Darwin-XNU
This purely an academic exercise to deepen my personal understanding of how the kernel works.  My plan is to rewrite Darwin using Swift and Assembly as much as possible.  Swift has been chosen because it is one of three easily available languages on MacOS, and because I enjoy working with Swift more than C or Objective-C.  I also feel that by making a translation, it could help deepen my understanding of both Swift and C.  As part of my coding process, I also plan to use XCode for ease of navigation.  I considered using Terminal with VIM as my code editor, but my experience with it is limited, and as far as I am aware, there is not a plug-in for Swift code completion at the time of I wrote this that is as good as XCode.

As the basis for the kernel, I am using Darwin-XNU.  My reason is that I really enjoy working with Apple operating systems and Darwin is at the heart of each.  This project is by no means intended to be competitive project.  If Apple sees some of the code here and uses it in there future projects, I would feel honored.  Writing a kernel is a monolithic task and as only a single person with very limited knowledge of “what’s under the hood”, this project is unlikely to ever be completed.  Or perhaps I should say, it is unlikely the projects end game will result in a fully functioning, distribution-ready kernel.  Again, this is an academic project that I hope will help me in my ability and understanding of developing applications to run on Apple operating systems.

## Research and Documentation
The inspiration and basis of my research is Darwin-XNU repository found here:

[Darwin-XNU](https://github.com/apple/darwin-xnu)

As the Darwin-XNU repository has very limited documentation, and the documentation that I have found is rather cryptic it is so “bare-bones”, I have also opted to utilize two main sources in my development process:

[Mac OS X Internals:  A Systems Approach](https://www.informit.com/store/mac-os-x-internals-a-systems-approach-9780321278548)

[MacOS and iOS Internals, Vol. I-III](http://newosxbook.com/index.php)

It is my intention to use this wiki coupled with issues to keep track of what I have learned, what needs to be implemented, and the reasoning behind implementation choices.

## The Proposed Development Process
- Document the elements learned from the above two resources to have an understanding of what a particular segment of code is being used to achieve
- Produce issues (potentially grouped into Milestones for organization and percentage completed data) to identify the components that need translation
- Begin the process of working with the source code and text to identify how each component may be translated which will be documented in each associated issue
- Implement components based upon research and associated Darwin-XNU implementation

My hope is that the resulting components of the kernel will be well documented for myself if I come back to something after a time, or for other people who are also seeking answers to similar questions.
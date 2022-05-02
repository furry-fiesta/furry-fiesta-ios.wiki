This document provide guidance on distinguishing between production and development resources.

## Motivation

To goal of separating the resources that are included for development purpose only from the production resources is manyfold.
Firstly, it helps keeping the app’s binary at bay by not compiling unnecessary resources into it. Shipping placeholder data in production environment by accident is going to be more difficult. It also reveals more explicitly which code and assets are used for production and for development only. 
Lastly, if we follow similar approach when organising our packages, we could even reduce our build times.

But why would we have so many development resources that could have a significant impact on all the above?
When building SwiftUI views, it comes handy to generate previews from them, not just a single one, but at least a few with different configurations. For that we also need to provide sample data to be displayed on those previews. And by the way, those data could be used in tests, to avoid unnecessary duplications. Other than previews, SwiftUI views and modifiers can also be included in the Library which can come handy for developers to explore UI components and their APIs. But that requires some additional code as well, which again, doesn’t need to be included in the production app at all.

## How 

### Xcode project

In Xcode projects the whole thing is fairly straightforward. There is a Development Assets section on the General tab for each targets. We can set specific files or whole directories here that won’t be built into the production app. The only caveat is that this needs to be set for each of the targets of the project (e.g. iOS and macOS) separately. But that makes sense, you might wanna use different sized or aspect ratio images for different platforms.

￼![Xcode project settings for development assets](https://user-images.githubusercontent.com/15015622/166264178-a96bea82-6b43-4a7c-ab23-80c215a6cfb4.png#gh-light-mode-only)

![Xcode project settings for development assets](https://user-images.githubusercontent.com/15015622/166264227-8a2621f3-5585-4383-be4e-4ebda0a554fc.png#gh-dark-mode-only)

### Swift package

I couldn’t find an out of the box solution for adding development assets to Swift Packages, however there is a way to do so. But, like everything in software engineering, it’s has its own benefits as well as setbacks. 

Let’s see a way for the separation.
First deal with the file system and create a new subfolder of Sources, named Previews. Then we update the package description, by creating a target with the same name as the folder we created. SPM will look for a folder with the name of the target unless we specify a path. The target needs to depend on the “main” target of the package as we’re add previews of its content. Finally we create a library that depends on our new target, so Xcode can build the source files to render the SwiftUI previews.

We can also define our library items here, declared private as Xcode scans all source files of the whole workspace without building.

![Swift Package description with separate target for previews](https://user-images.githubusercontent.com/15015622/166264534-87ee08a8-2f05-41d3-bcc4-5f9d5e37c444.png#gh-light-mode-only)
￼
![Swift Package description with separate target for previews](https://user-images.githubusercontent.com/15015622/166264558-409f574a-89e8-40df-bcd3-47bffb96d8d4.png#gh-dark-mode-only)

This structure doesn’t only help to cut back the production binary size, or help developers distinguish the development resources easily, but can also speed up build time. Whenever we build the whole project, or packages that depends on other packages, all the preview and library related codes don’t have to be compiled.

However there are some major drawbacks of this approach. The most obvious is that the previews are not in the same file as the UI implementation. But that’s easy to solve as we can pin previews in the editor. The more severe issues though, that previews won’t automatically refresh when you change the code, nor you can select subviews of the view to use the accessibility or attributes inspector. This is because they’re in two separately built target, so if you’re working on the implementation, the preview target won’t be selected and won’t be built, so the preview won’t update. Or if the preview target is selected, even though it depends on the main target, the preview won’t trigger a rebuild on the main target when its code has changed.

## Decision

Software engineering is a balancing act, where we need to understand the pros and cons and evaluate the best way forward based on our own situation. 
In a large scale project, where the build time is a major issue, I’d might opt in for this premature approach personally. But currently, we barely have anything to compile and in an early stage like this, we probably gonna iterate on the UI quite frequently. So having live previews, without having to switch back and forth between targets is more important than shaving off a few milliseconds of the build time.
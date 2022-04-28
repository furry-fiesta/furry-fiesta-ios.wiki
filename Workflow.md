## Phases of our workflow

To guarantee that we won’t drown in tech debts and fragile legacy codes while we stay agile and nimble, we split our workflow into three distinct phases that follows each other. A feature development is considered  done only after all three phases are completed. However, if the idea validation fails in phase one there is no need to complete the remaining two phases, but be sure to document the key take aways and remove any related changes.

### Create MVP
- only internal use or limited access
- to validate or iterate on an idea
- collect tech debts during the process
- tag MVP on GitHub

### Release to production
- polish the feature with all the requirements
- inform the user of major feature updates (e.g. AppStore event)
- collect tech debts during the process
- tag release on GitHub

### Work on tech debts
- go down the rabbit hole: building on fragile fundamentals will slow us down exponentially
- document and publish the changes: why, what, how
- update guidances if needed

## Guidelines to development for production

These are (some of) the things we eventually need to have documentation or guideline for. The list isn’t complete and it’s also not set in stone, just a brainstorm. We don’t need to write these upfront. We start with the MVP phase then we polish our code for production, and after that we document our best practices (or changes in them) during the “work on tech debt” phase.

These documentations will help us share knowledge easier and be useful as a decision log. When we document our judgement calls we’ll able to see later on whether the initial premise still stands or we have a good reason to improve or change the status quo.

### Tooling

- Project structure 
    - Sandbox apps
    - Packages: dev vs released, collections
    - Preview Contents
    - TODO: Dani check “Advanced project settings” WWDC video

- CI/CD tool
    - Logging
    - Unit, Integration, UI tests
    - Xcode cloud workflows
    - Feature flags

### Inclusion

- Add localization workflow
    - [best practice for views](https://developer.apple.com/documentation/SwiftUI/Preparing-Views-for-Localization)
    - [double length pseudo / right to left pseudo](https://developer.apple.com/documentation/xcode/preparing-your-interface-for-localization)
    - [consider device/width specific values](https://developer.apple.com/documentation/xcode/creating-width-and-device-variants-of-strings)
    - [consider asset (image, color) localization](https://developer.apple.com/documentation/xcode/localizing-assets-in-a-catalog)

- Accessibility
    - Test with VoiceOver
    - Test with Dynamic type

### Tech stack / Know how

- Donate intents
    - So Siri can create suggestions instead of us building it
    - See how it can be combined/integrated into navigation
    - Universal links, deep linking

- Database
    - Sync between devices
    - Investigate in robust but easy migration
    - Search through Spotlight API

- Patterns
    - Architecture
    - Data fetching
    - Etc.

- Design library
    - Add SwiftUI Preview
    - Add them to component library
    - Document their purpose, API, configurations, add visuals

- Innovate
    - Use new APIs and deprecate old ones
    - Check new features of the platforms
    - Siri, Shortcut, AppClip, Widget, etc
    - Add rule for supported OS versions

### Distribution and marketing

- AppStore
    - Proper previews for each platform
    - Add events if possible (major update / challenges / competitions)
    - Optimise / customise app store page

- Documentation
    - Document Public APIs (header comments)
    - Generate DooC from comments
    - Create “tutorials” for public packages if needed
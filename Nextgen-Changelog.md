# Seed Language

This update introduces the **Seed Language**! Instead of writing incomprehensible number salad for your headers and plandos, you can now use this basic programming language which seedgen will compile into the incomprehensible stuff. Old headers and plandos will no longer work with this version!

Headers written in the new Seed Language are now called **Snippets** (it's been some years since the name Headers was accurate 😅). You can check the official Snippets for examples.  
Plandos are now compiled by seedgen, which gives them access to the same features like Snippets, such as splitting the code into multiple files.

The Seed Language has some capabilities the Header Language didn't support:

- Basic math operations
- Automatic custom uberState assignment
- Create free messages, which don't interact with other messages and can be fully controlled in their lifetime, position, size etc.
- Store values of all types in temporary variables
- More intuitive evaluation of compile-time conditionals
- Interpolating keybinds in messages works for randomizer-specific binds

# Changes

- Multiworld placement tweaks

# Fixes

- Fixed Motay spamming you when fighting Hornbug before opening the Voice Door

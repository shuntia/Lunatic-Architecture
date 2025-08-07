# How the UI works

The UI is a component. It acts like a plugin but it is a statically linked and compiled piece of software.

The bus 3 is guaranteed to be occupied, either by the UI or Plugin::None which silently ignores every message.

The main UI is (going to be)created using a UI framework called [egui](https://egui.rs). It is similar to that of the Elm architecture.

I'll need to learn more about egui before I can actually call something a "UI".
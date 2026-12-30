gpui_platform_macos: Build main and Dock `NSMenu` hierarchies and drop replaced menus outside the platform mutex to avoid deadlocks when AppKit invokes menu delegate callbacks synchronously.

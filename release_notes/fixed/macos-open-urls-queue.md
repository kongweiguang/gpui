gpui_platform_macos: Queue `application:openURLs:` events that arrive before `on_open_urls` is registered or during a reentrant callback, then drain them in order outside the platform mutex.

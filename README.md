# khray-corder (archived)

> **This project has been replaced by [khraycorder](https://github.com/mansoorkhateeb/khraycorder-rust)**,
> a rewrite in Rust that records with about 1% CPU, using a zero-copy GPU pipeline and Intel Quick
> Sync encoding. **Use that one.** This repo is kept read-only for history.

My first screen recorder (2024): a small **Electron** app that lists your screens and windows with
`desktopCapturer`, shows a live preview, and records the chosen source to a WebM file with the
browser's `MediaRecorder`.

```bash
npm install
npm start
```

Built with Electron 8 and Electron Forge.

## License

[MIT](LICENSE)

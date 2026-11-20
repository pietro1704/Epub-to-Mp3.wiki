# Wiki: EPUB to MP3

EPUB reading and audiobook conversion across native Apple, Flutter and browser
clients, with shared Rust conversion behavior. Format/provider support varies by
adapter; product targets and retained legacy code do not prove current support.

- CLI: `crates/converter-cli/`, using the embedded Rust pipeline.
- Web: Rails (Hotwire) client plus Rust/WASM and browser Piper.
- Apple: native UIKit/AppKit with embedded `converter-ffi`.
- Linux/Windows/Android: Flutter with registered Rust adapters.
- Hosted compatibility API: separate Rust `converter-server` deployment.

Piper `pt_BR-faber-medium` is primary. Installed system TTS is the default fallback
where supported, preferring Apple Luciana for Brazilian Portuguese when available.
Explicit job selections win. Edge requires consent; models require an explicit
installation action. Browser native speech is listening-only; MP3 export needs Piper.

## Pages

- [Getting Started](Getting-Started)
- [CLI and Web](CLI-and-Web)
- [Desktop, Mobile and Releases](Desktop-Mobile-and-Releases)
- [Architecture](Architecture)
- [Configuration and Performance](Configuration-and-Performance)
- [Deployment and Hugging Face Spaces](Deployment-and-HF-Spaces)
- [Troubleshooting](Troubleshooting)
- [Contributing and Security](Contributing-and-Security)

Current behavior requires source inspection and evidence from the actual
adapter. This wiki update is local; it does not publish or validate a service.

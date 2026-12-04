# UnixTime

Client-side Unix epoch timestamp converter and live UTC clock.

**Live site:** [https://unixtime.othrys.be](https://unixtime.othrys.be)

## How it works

UnixTime runs entirely in your browser. Conversions and display logic execute locally on your device—nothing you enter is uploaded to a server. No account is required. The tool does not use tracking cookies.

## Run locally

Build static assets, then serve the output directory with any static file server:

```sh
python build.py
python -m http.server 8080 --directory dist
```

Open [http://localhost:8080](http://localhost:8080).

For a quick check without building, serve the project root (for example `python -m http.server 8080`) and open the generated pages as your setup expects.

Optional smoke tests:

```sh
python tests/smoke.py
```

## License

See [LICENSE](LICENSE).
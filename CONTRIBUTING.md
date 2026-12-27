# Contributing to Raku

Contributions are welcome. By participating, you agree that your contributions will be distributed under the project's MIT License.

## Before you start

- Search existing issues and pull requests to avoid duplicating work.
- For large changes, open an issue first to discuss the design.
- Keep changes focused and consistent with Raku's lightweight, minimal approach.

## Development

1. Fork the repository.
2. Clone your fork:
   ```sh
   git clone https://github.com/<your-username>/raku.git
   cd raku
   ```
3. Create a descriptive branch:
   ```sh
   git switch -c fix/short-description
   ```
4. Build and run:
   ```sh
   cargo build
   cargo run
   ```
5. Test your changes on a Linux desktop with GTK 4.8 or newer.
6. Commit your changes and push your branch.
7. Open a pull request against `main`.

## Pull requests

Please include:
- A concise summary of the change.
- The reason for the change.
- Steps used to test it.
- Screenshots or recordings for visible UI changes, when useful.

Keep pull requests focused. Avoid unrelated formatting changes or unnecessary dependencies.

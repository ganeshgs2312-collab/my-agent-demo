# Contributing Guidelines

Thank you for considering contributing to **my-agent-demo**! We welcome contributions of all kinds, whether they are bug fixes, new features, documentation improvements, or other enhancements.

## Getting Started

1. **Fork the repository**
   - Click the "Fork" button at the top right of the repository page.
2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch** for your work:
   ```bash
   git checkout -b <feature-or-fix-name>
   ```
4. **Make your changes**
   - Follow the coding style guidelines (see below).
5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
6. **Push to your fork**
   ```bash
   git push origin <feature-or-fix-name>
   ```
7. **Open a Pull Request**
   - Navigate to the original repository and click "New pull request".
   - Provide a clear title and description of your changes.
   - Reference any related issues using `closes #<issue-number>`.

## Coding Style

- Use **Python 3.8+** syntax.
- Follow the [PEP 8](https://pep8.org/) style guide.
- Run the provided linter (`flake8`) and formatter (`black`) before committing.
- Keep line length to a maximum of 88 characters.

## Testing

- Add or update unit tests for any new functionality.
- Run the test suite locally:
  ```bash
  pytest
  ```
- Ensure all tests pass before submitting a PR.

## Documentation

- Update the `README.md` if your changes affect usage or installation.
- Add docstrings to public functions and classes.

## Issues

- Search existing issues before opening a new one.
- Provide a clear description, steps to reproduce, and expected vs. actual behavior.

## Code of Conduct

All contributors are expected to follow the [Contributor Covenant Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).

## Thank You!

Your contributions help make this project better for everyone. Thank you for your time and effort!

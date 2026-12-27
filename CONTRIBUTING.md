# Contributing Guidelines

Thank you for considering contributing to **my-agent-demo**! We welcome contributions of all kinds, whether it’s bug reports, feature enhancements, documentation improvements, or code changes.

## How to Contribute

1. **Fork the repository**
   - Click the **Fork** button at the top right of the repository page.

2. **Clone your fork**
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```

3. **Create a new branch**
   ```bash
   git checkout -b <descriptive-branch-name>
   ```
   Use a clear and concise name, e.g., `fix-typo-readme` or `add-logging`.

4. **Make your changes**
   - Follow the existing code style and conventions.
   - Ensure that any new functionality includes appropriate tests.

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
   Write meaningful commit messages.

6. **Push to your fork**
   ```bash
   git push origin <descriptive-branch-name>
   ```

7. **Open a Pull Request**
   - Go to the original repository and click **New Pull Request**.
   - Provide a clear title and description of your changes.
   - Reference any related issues using `closes #<issue-number>`.

## Code Style

- Use **PEP 8** for Python code (run `flake8` or similar linters).
- Keep lines under 80 characters where possible.
- Include docstrings for all public functions and classes.

## Testing

- Run the existing test suite with `pytest` to ensure nothing breaks.
- Add new tests for any new functionality or bug fixes.

## Reporting Issues

- Search existing issues before opening a new one.
- Provide a clear description, steps to reproduce, and any relevant logs or screenshots.

## License

By contributing, you agree that your contributions will be licensed under the same MIT License as the project.

---

We appreciate your help in making this project better! If you have any questions, feel free to reach out via the issue tracker.

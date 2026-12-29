# Contributing to 46th Gloucester Scout Group
Contributions to 46th Gloucester Scout Group's projects are welcome!

Our projects help families get involved in Scouting and support volunteers in running the group.

## How to Contribute
There are several ways to contribute to our projects.

- **Report security vulnerabilities** [privately through GitHub](SECURITY.md)
- **Report other bugs** by opening an issue and describing the problem you encountered
- **Fix bugs** by submitting a pull request with a proposed fix
- **Request features** by suggesting a new feature or improvement in an issue
- **Improve documentation** by submitting a pull request with your changes

Keep group photographs, private records and credentials out of public repositories, including issues and pull requests. Use placeholders in previews and screenshots.

## Submitting a Pull Request
- Fork the repository if you do not have write access
- Create a new branch from `main` for one independent change
- Make your changes and write tests if applicable
- Commit and push your branch
- Submit a pull request to the `main` branch of the original repository

### Pull Request Title Convention
Pull request titles must follow the [Conventional Commits specification](https://www.conventionalcommits.org/en/v1.0.0/). Use the format `<type>: <description>`, for example `fix: correct the Cubs meeting time`.

Choose the type that best describes your change.

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, etc.)
- `refactor`: A code change that neither fixes a bug nor adds a feature
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries such as documentation generation
- `ci`: Changes to GitHub Actions workflows or configuration

## Testing Guidelines
To ensure that changes work as expected, follow the testing instructions in the project's `SETUP.md` where available.

- Write tests for all new features or bug fixes
- Use the Python `unittest` framework and the Node.js test runner for the Volunteer Hub
- Check visible changes on mobile and desktop and try navigating with a keyboard
- Ensure all tests pass before submitting a pull request
- Resolve review conversations and wait for the required GitHub checks to pass before merging

## License
By contributing code or documentation, you agree that your contributions will be licensed under the MIT License. Photographs, Scouts branding and third-party assets retain their respective rights and licences.

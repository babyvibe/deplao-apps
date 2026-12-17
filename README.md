# Deplao Apps

**Build, publish, and extend the Deplao ecosystem.**

Deplao Apps is the central application registry for the Deplao ecosystem, where developers can publish applications, plugins, integrations, and tools for Deplao users.

We welcome developers to build and share their applications with the community.

## Publish Your App

Publishing an app to Deplao is simple and free.

### 1. Prepare your application

Create and maintain your application in your own GitHub repository.

Before submitting, make sure your application includes:

- A clear application name and description.
- An application icon.
- Installation and usage instructions.
- Supported Deplao versions.
- A stable release.
- Licensing information.

### 2. Fork this repository

Fork the [deplao-apps](https://github.com/babyvibe/deplao-apps) repository to your GitHub account.

### 3. Register your application

Open `catalog.json` and add your application to the `apps` array using the existing catalog structure.

Example:

```json
{
  "id": "io.github.yourusername.myapp",
  "name": "My App",
  "repo": "yourusername/my-deplao-app",
  "summary": "A short description of your application.",
  "author": "yourusername",
  "category": "productivity",
  "minDeplaoVersion": "26.11.0",
  "icon": "https://raw.githubusercontent.com/yourusername/my-deplao-app/main/icon.svg",
  "i18n": {
    "en": {
      "name": "My App",
      "summary": "English description."
    },
    "zh-CN": {
      "name": "My App",
      "summary": "Chinese description."
    }
  }
}
```

### 4. Submit a Pull Request

Commit your changes and create a Pull Request targeting the `main` branch of this repository.

Recommended PR title:

`Add app: My App`

Include the following information in your Pull Request:

- Application name.
- GitHub repository URL.
- Application description.
- Screenshots or demo video, if available.
- Required permissions and dependencies.
- Supported platforms and Deplao versions.

### 5. Review and publication

The Deplao team will review your submission for functionality, compatibility, security, and compliance with the submission guidelines.

If changes are required, we will provide feedback directly in your Pull Request.

Once approved and merged, your application will be included in the Deplao App Catalog and become available to users after the catalog is synchronized.

## Catalog Fields

| Field | Description |
|---|---|
| `id` | Unique application identifier |
| `name` | Application display name |
| `repo` | GitHub repository in owner/repository format |
| `summary` | Short application description |
| `author` | Application developer or organization |
| `category` | Application category |
| `minDeplaoVersion` | Minimum supported Deplao version |
| `icon` | Public HTTPS URL to the application icon |
| `i18n` | Localized names and descriptions |
| `featured` | Reserved for the Deplao team |

## Update Your App

Developers are responsible for maintaining their own applications and releases.

To update your application:

- Publish a new release in your application's repository.
- Submit another Pull Request if catalog information needs to be updated.
- Update compatibility requirements when necessary.

## Submission Guidelines

All submitted applications must:

- Provide clear and accurate information.
- Use a unique and consistent application ID.
- Respect user privacy and data security.
- Disclose required permissions and external services.
- Avoid malicious code, unauthorized data collection, and misleading behavior.
- Respect intellectual property and third-party licenses.

The Deplao team reserves the right to reject, suspend, or remove applications that violate these guidelines or pose security risks to users.

## Developer Support

Need help building or publishing your application?

- [Deplao Website](https://deplaoapp.com)
- [GitHub Issues](https://github.com/babyvibe/deplao-apps/issues)
- [Submit a Pull Request](https://github.com/babyvibe/deplao-apps/pulls)
- [Application Catalog](./catalog.json)

## License

Each application is maintained and licensed independently by its respective developer.

---

**Build together. Grow together. Powered by Deplao.**

# E-Bikes Lightning Web Components Application

![ebikes-logo](ebikes-logo.png)

**Author:** Ankit Kumar (ankit.kr7073@gmail.com)  
**Version:** 1.0.0  
**License:** MIT

## About This Project

E-Bikes is a comprehensive Salesforce Lightning Web Components application that demonstrates modern web development practices and Salesforce platform capabilities. This application helps manage electric bicycle products and reseller orders using a rich, interactive user experience.

## Features

- **Product Management**: Comprehensive product catalog with detailed specifications
- **Order Management**: Streamlined order processing and tracking
- **Lightning Web Components**: Modern, performant component architecture
- **Experience Cloud Integration**: Public-facing website for customers
- **Real-time Updates**: Platform Events and Change Data Capture integration
- **Responsive Design**: Mobile-first, accessible user interface
- **Test Coverage**: Comprehensive Jest tests for Lightning Web Components

## Table of Contents

- [Installing E-Bikes using a Scratch Org](#installing-e-bikes-using-a-scratch-org)
- [Installing E-Bikes using a Developer Edition Org](#installing-e-bikes-using-a-developer-edition-org)
- [Development Tools](#development-tools)
- [Testing](#testing)
- [Contributing](#contributing)

## Installing E-Bikes using a Scratch Org

1. **Set up your environment:**
    - Enable Dev Hub in your Trailhead Playground
    - Install Salesforce CLI
    - Install Visual Studio Code
    - Install the Visual Studio Code Salesforce extensions

1. **Authorize your hub org:**
    ```bash
    sf org login web -d -a myhuborg
    ```

1. **Clone the repository:**
    ```bash
    git clone https://github.com/ankitkumar09/e-bikes-lightning-web-components
    cd e-bikes-lightning-web-components
    ```

1. **Create a scratch org:**
    ```bash
    sf org create scratch -d -f config/project-scratch-def.json -a ebikes
    ```

1. **Deploy the application:**
    ```bash
    sf project deploy start
    ```

1. **Assign permission sets:**
    ```bash
    sf org assign permset -n ebikes
    sf org assign permset -n Walkthroughs
    ```

1. **Import sample data:**
    ```bash
    sf data tree import -p ./data/sample-data-plan.json
    ```

1. **Publish the Experience Cloud site:**
    ```bash
    sf community publish -n E-Bikes
    ```

1. **Deploy guest user profile metadata:**
    ```bash
    sf project deploy start --metadata-dir=guest-profile-metadata -w 10
    ```

1. **Open the org:**
    ```bash
    sf org open
    ```

1. **Activate theme:** In Setup, under Themes and Branding, activate the **Lightning Lite** theme.

1. **Launch the app:** In App Launcher, select the **E-Bikes** app.

## Installing E-Bikes using a Developer Edition Org

1. **Clone the repository:**
    ```bash
    git clone https://github.com/ankitkumar/e-bikes-lightning-web-components
    cd e-bikes-lightning-web-components
    ```

1. **Authorize your org:**
    ```bash
    sf org login web -s -a mydevorg
    ```

1. **Enable Experiences:**
    - In Setup, select Settings under Digital Experiences
    - Enable Digital Experiences
    - Enable ExperienceBundle Metadata API

1. **Configure site metadata:**
    - Edit `force-app/main/default/sites/E_Bikes.site-meta.xml`
    - Update `<siteAdmin>` with your username
    - Update `<siteGuestRecordDefaultOwner>` with your username
    - Update `<subdomain>` with your domain name

1. **Remove conflicting fields:**
    - In Object Manager, delete the Product picklist field from the Case object

1. **Deploy the application:**
    ```bash
    sf project deploy start -d force-app
    sf org assign permset -n ebikes
    sf data tree import -p ./data/sample-data-plan.json
    sf community publish -n E-Bikes
    sf project deploy start --metadata-dir=guest-profile-metadata -w 10
    ```

1. **Open and configure:**
    ```bash
    sf org open
    ```
    - Activate Lightning Lite theme in Setup
    - Launch E-Bikes app from App Launcher

## Development Tools

### Prerequisites

Install Node.js LTS and project dependencies:
```bash
npm install
```

### Code Formatting

Format code using Prettier:
```bash
npm run prettier
```

### Code Linting

Run ESLint to check code quality:
```bash
npm run lint
```

### Pre-commit Hook

Husky automatically runs formatting and linting on commit.

## Testing

### Unit Tests

Run Jest tests for Lightning Web Components:
```bash
npm test
```

Watch mode for development:
```bash
npm run test:unit:watch
```

Generate coverage report:
```bash
npm run test:unit:coverage
```

### UI Tests

Run end-to-end tests with UTAM:
```bash
npm run test:ui:compile
npm run test:ui:generate:login
npm run test:ui
```

## Project Structure

```
force-app/
├── main/default/
│   ├── applications/      # Custom applications
│   ├── classes/           # Apex classes
│   ├── experiences/       # Experience Cloud sites
│   ├── lwc/              # Lightning Web Components
│   ├── objects/          # Custom objects and fields
│   ├── tabs/             # Custom tabs
│   └── ...
```

## Key Components

- **Product Management**: Product catalog, families, and specifications
- **Order Processing**: Order creation, tracking, and management
- **Customer Portal**: Experience Cloud site for customer interactions
- **Analytics**: Product insights and order analytics

## Contributing

This is a personal project by Ankit Kumar. For questions or suggestions, please contact ankit.kr7073@gmail.com.

## License

MIT License - See LICENSE file for details

## Author

**Ankit Kumar**  
Email: ankit.kr7073@gmail.com  
GitHub: https://github.com/ankitkumar

---

Built with ❤️ using Salesforce Lightning Web Components
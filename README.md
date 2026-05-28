# ZenithLoom - E7CP0NM

[![Build Status](https://github.com/zenithloom/e7cp0nm/actions/workflows/ci.yml/badge.svg)](https://github.com/zenithloom/e7cp0nm/actions/workflows/ci.yml)
[![Test Coverage](https://codecov.io/gh/zenithloom/e7cp0nm/branch/main/graph/badge.svg)](https://codecov.io/gh/zenithloom/e7cp0nm)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Ruby Version](https://img.shields.io/badge/Ruby-3.2.2-brightgreen.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/Rails-7.1.3-blue.svg)](https://rubyonrails.org/)
[![Dependency Status](https://gemnasium.com/badges/github.com/zenithloom/e7cp0nm.svg)](https://gemnasium.com/github.com/zenithloom/e7cp0nm)

---

## About The Project

Welcome to **ZenithLoom - E7CP0NM**! This project represents a groundbreaking leap in the world of curated marketplaces. ZenithLoom is an ambitious Ruby on Rails application designed to be the premier digital loom, weaving together the finest threads of craftsmanship, innovation, and community. Our unique identifier, E7CP0NM, signifies the project's internal codename, hinting at its intricate architecture and the dedicated focus on delivering unparalleled quality.

In an increasingly commoditized world, authenticity and extraordinary quality are rare treasures. ZenithLoom addresses this critical need by providing a sophisticated, secure, and inspiring platform for discerning individuals to discover, acquire, and trade truly exceptional artisan-crafted physical goods and cutting-edge digital collectibles. We believe in empowering master artisans and visionary creators, providing them with a global stage where their unique creations can reach connoisseurs and collectors who truly appreciate their value.

Our vision extends beyond a simple e-commerce platform. ZenithLoom aims to foster a vibrant ecosystem where artistic expression thrives, provenance is immutable, and the discovery of beauty is an immersive, intelligent experience. We leverage the robust capabilities of Ruby on Rails, augmented by modern web technologies and innovative integrations, to deliver a platform that is as elegant to use as the products it showcases.

### The Problem ZenithLoom Solves

*   **Lack of Authenticity & Provenance:** Many marketplaces struggle with verifying the authenticity of high-value goods. ZenithLoom integrates robust provenance tracking, particularly for digital assets via blockchain, and rigorous vetting for physical artisans.
*   **Fragmented Discovery:** Finding truly unique, high-quality artisanal goods or bespoke digital art often requires extensive, manual searching across countless niche platforms. Our AI-powered curation simplifies and enhances this discovery.
*   **Limited Creator Empowerment:** Artisans and digital artists often face high fees, limited exposure, and a lack of direct connection with their audience. ZenithLoom offers competitive rates, global reach, and direct buyer-seller interaction tools.
*   **Subpar User Experience:** Generic e-commerce platforms often fail to provide an engaging, immersive experience befitting high-end items. ZenithLoom is meticulously designed for aesthetic appeal and intuitive interaction.

### Our Mission

To elevate the standard of digital commerce by becoming the definitive global destination for authenticated, high-quality artisanal goods and pioneering digital collectibles, fostering a community built on creativity, trust, and shared appreciation for excellence.

---

## Key Features

ZenithLoom is packed with features designed to provide a seamless, secure, and delightful experience for both creators and collectors.

### Core Marketplace Functionality

*   **Robust User Authentication & Authorization:** Secure sign-up/login, distinct roles for Buyers, Sellers (Artisans/Creators), and Administrators, powered by Devise.
*   **Intuitive Product Listings:** Creators can effortlessly list physical goods (with variations, stock management, detailed descriptions, high-resolution imagery, and video walkthroughs) and digital collectibles (with metadata, file uploads, and specific blockchain attributes).
*   **Dynamic Shopping Cart & Secure Checkout:** A persistent shopping cart with a streamlined, multi-step checkout process leveraging Stripe for secure payment processing (credit cards, digital wallets).
*   **Comprehensive Order Management:** Buyers can track orders in real-time; Sellers can manage inventory, fulfill orders, and track shipments; Administrators have a full overview of all transactions.
*   **Personalized User Profiles:** Rich profiles for both buyers and sellers, showcasing purchase history, wishlists, creations, reviews, and activity.
*   **Advanced Search & Filtering:** Powerful search capabilities with numerous filters (category, price range, material, style, origin, digital asset type, etc.) for effortless discovery, powered by Algolia for speed and relevance.
*   **Review & Rating System:** A transparent system for buyers to leave reviews and ratings for products and sellers, building community trust and guiding purchasing decisions.

### Differentiating & Innovative Features

*   **AI-Powered Curation & Recommendation Engine:** Our proprietary recommendation algorithm learns user preferences and browsing behavior to suggest highly relevant products, ensuring personalized discovery and increasing engagement. This extends to curated collections and spotlight features.
*   **Blockchain-Backed Digital Asset Provenance (NFTs):** For digital collectibles, we integrate with blockchain technologies (e.g., Ethereum/Polygon via services like OpenSea API or custom smart contracts) to ensure immutable proof of ownership, authenticity, and transaction history. Buyers receive an actual NFT representing their digital purchase.
*   **Real-time Buyer-Seller Communication:** Integrated chat functionality (powered by Action Cable) allows direct, real-time communication between interested buyers and sellers for queries, custom order discussions, or support.
*   **Subscription Models & Exclusive Access:** Optionally, users can subscribe to premium tiers for early access to exclusive drops, members-only collections, enhanced analytics for sellers, or dedicated concierge services.
*   **Internationalization (i18n) & Multi-currency Support:** The platform is built with global reach in mind, supporting multiple languages and automatically converting prices to the user's preferred currency.
*   **Robust Admin Dashboard:** A custom-built, powerful administrative interface providing comprehensive control over users, products, orders, categories, site content, and analytics.
*   **High-Performance Media Handling:** Integration with Cloudinary for efficient storage, optimization, and delivery of high-resolution images, videos, and even 3D models for product previews.
*   **Wishlist & Collections:** Users can save items to personalized wishlists and create public or private collections of their favorite finds.
*   **Event-Driven Architecture with Background Jobs:** Leverages Sidekiq and Redis for handling asynchronous tasks like image processing, email notifications, blockchain interactions, and data analytics, ensuring a smooth and responsive user experience.
*   **API-First Design Principles:** While primarily a web application, ZenithLoom is built with an extensible API foundation, allowing for future integrations with mobile applications, external data sources, or partner platforms.

---

## Technologies Used

ZenithLoom is built on a modern, robust, and scalable technology stack, predominantly using the Ruby on Rails framework.

*   **Backend:**
    *   **Ruby:** `3.2.2`
    *   **Ruby on Rails:** `7.1.3` (Utilizing Hotwire for a rich, SPA-like experience with minimal JavaScript, import maps for modern JS management, and Turbo Streams/Frames for real-time updates).
    *   **Database:** `PostgreSQL` (Relational database, robust and scalable).
    *   **Caching & Background Jobs:** `Redis` (Used for caching frequently accessed data and as a backend for Sidekiq).
    *   **Asynchronous Processing:** `Sidekiq` (For handling background jobs such as email delivery, image processing, blockchain transactions, and data aggregation).
    *   **Search Engine:** `Algolia` (For fast, relevant, and typo-tolerant search capabilities).
    *   **Payment Gateway:** `Stripe` (Secure and comprehensive payment processing).
    *   **Cloud Storage & Media Optimization:** `Cloudinary` (For efficient storage, transformation, and delivery of all media assets).
    *   **Authentication:** `Devise` (Flexible authentication solution for Rails).
    *   **Authorization:** `Pundit` (Elegant authorization policies for fine-grained access control).
    *   **API Documentation:** `Rswag` (If an external API is built out, for Swagger/OpenAPI documentation generation).

*   **Frontend:**
    *   **HTML5 & CSS3:** Semantic markup and modern styling.
    *   **Tailwind CSS:** Utility-first CSS framework for rapid and consistent UI development.
    *   **JavaScript (ES6+):** Enhanced with `Hotwire` (Turbo, Stimulus) for dynamic, reactive interfaces and `Import Maps` for managing modern JavaScript dependencies.
    *   **Action Cable:** For real-time features like chat and notifications.

*   **Testing:**
    *   **RSpec:** Behavior-Driven Development (BDD) framework for unit, integration, and feature testing.
    *   **Capybara:** For simulating user interactions in feature tests.
    *   **FactoryBot:** For easily creating test data.
    *   **Faker:** For generating realistic dummy data in tests and seeds.

*   **Development & Deployment:**
    *   **Docker & Docker Compose:** For consistent development environments and containerized deployment.
    *   **Git:** Version control.
    *   **GitHub Actions:** For Continuous Integration (CI) and Continuous Deployment (CD).
    *   **Heroku/AWS ECS:** (Planned/potential deployment targets for scalable cloud infrastructure).

---

## Installation

To get ZenithLoom up and running on your local machine for development or testing, follow these detailed steps.

### Prerequisites

Ensure you have the following installed on your system:

*   **Ruby:** Version `3.2.2` (We recommend using `rbenv` or `RVM` for managing Ruby versions).
*   **Rails:** Version `7.1.3`
*   **PostgreSQL:** Version `14+`
*   **Redis:** Version `6+`
*   **Node.js:** Version `18+` (Required for JavaScript asset compilation).
*   **Yarn:** Version `1.x` or `npm` (For managing JavaScript packages, depending on your preference. ZenithLoom currently uses `import maps` which reduces direct `yarn`/`npm` dependency but `esbuild` still relies on Node/NPM).
*   **Bundler:** `gem install bundler`

### Step-by-Step Guide

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/zenithloom/e7cp0nm.git
    cd e7cp0nm
    ```

2.  **Install Ruby Version:**
    If using `rbenv`:
    ```bash
    rbenv install 3.2.2
    rbenv local 3.2.2
    ```
    If using `RVM`:
    ```bash
    rvm install 3.2.2
    rvm use 3.2.2 --default
    ```

3.  **Install Ruby Gems:**
    ```bash
    bundle install
    ```

4.  **Install JavaScript Dependencies:**
    While Rails 7 uses import maps, some build tools might still rely on Node.js packages.
    ```bash
    # If you have a package.json for specific tools like esbuild plugins
    yarn install # or npm install
    ```

5.  **Database Setup:**
    ZenithLoom uses PostgreSQL. Ensure your PostgreSQL server is running.
    ```bash
    # Create the database roles for development and test if they don't exist
    # (replace 'your_username' with your actual system username)
    # psql -c "CREATE ROLE your_username LOGIN CREATEDB;"
    # (you might need to run psql as the postgres user: sudo -u postgres psql)

    rails db:create
    rails db:migrate
    rails db:seed # Optional: Populate your database with some initial data
    ```

6.  **Environment Variables:**
    ZenithLoom requires several environment variables for external services (Stripe, Cloudinary, Algolia, etc.). Create a `.env` file in the root directory of the project based on `.env.example` and fill in your credentials.

    ```bash
    cp .env.example .env
    # Open .env and populate with your keys
    ```
    **Critical variables include:**
    *   `SECRET_KEY_BASE` (generate with `rails secret`)
    *   `STRIPE_PUBLISHABLE_KEY`
    *   `STRIPE_SECRET_KEY`
    *   `CLOUDINARY_CLOUD_NAME`
    *   `CLOUDINARY_API_KEY`
    *   `CLOUDINARY_API_SECRET`
    *   `ALGOLIA_APPLICATION_ID`
    *   `ALGOLIA_ADMIN_KEY`
    *   `DEFAULT_ADMIN_EMAIL`
    *   `DEFAULT_ADMIN_PASSWORD` (for seeding an admin user)

7.  **Start Background Jobs:**
    ZenithLoom uses Sidekiq for background processing. You need to start a Sidekiq worker process.
    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    (Ensure Redis is running, as Sidekiq depends on it.)

8.  **Start the Rails Server:**
    ```bash
    rails s
    ```
    The application should now be accessible in your web browser at `http://localhost:3000`.

### Dockerized Setup (Alternative)

For a more isolated and consistent development environment, you can use Docker.

1.  **Ensure Docker & Docker Compose are installed.**
2.  **Build the Docker images:**
    ```bash
    docker-compose build
    ```
3.  **Run database setup:**
    ```bash
    docker-compose run web rails db:create
    docker-compose run web rails db:migrate
    docker-compose run web rails db:seed # Optional
    ```
4.  **Start all services:**
    ```bash
    docker-compose up
    ```
    The application will be available at `http://localhost:3000`. Access the Sidekiq web UI at `http://localhost:3000/sidekiq`.

---

## Usage

Once ZenithLoom is running, you can:

1.  **Register as a User:** Sign up as a new buyer or apply to be a seller/artisan.
2.  **Explore Products:** Browse through categories, use the advanced search, and discover unique items.
3.  **Create a Listing (for Sellers):** If you've registered as a seller, navigate to your dashboard to create new product listings, upload media, and manage inventory.
4.  **Make a Purchase:** Add items to your cart and proceed through the secure checkout process.
5.  **Interact:** Use the real-time chat to communicate with sellers or buyers.
6.  **Manage Your Profile:** Update your information, view order history, or manage your listings.

For administrative tasks, log in with an admin account (created via seeds or manually promoted) and navigate to `/admin` to access the comprehensive admin dashboard.

---

## Running Tests

ZenithLoom boasts a comprehensive test suite to ensure reliability and prevent regressions.

To run all tests:
```bash
bundle exec rspec
```

To run specific tests (e.g., for a controller or model):
```bash
bundle exec rspec spec/models/product_spec.rb
bundle exec rspec spec/features/checkout_flow_spec.rb
```

We aim for high test coverage and encourage contributors to add tests for any new features or bug fixes.

---

## Deployment

ZenithLoom is designed for cloud deployment, utilizing Docker containers for consistency across environments and leveraging GitHub Actions for automated CI/CD.

Current deployment targets include:

*   **Staging Environment:** Automatically deployed to Heroku (or a similar PaaS) on pushes to the `develop` branch.
*   **Production Environment:** Deployed to AWS Elastic Container Service (ECS) with RDS for the database and ElastiCache for Redis, triggered manually after successful staging tests and approval.

Our CI/CD pipeline ensures:
1.  **Code Linting & Formatting:** (RuboCop, Prettier)
2.  **Automated Testing:** Full RSpec suite execution.
3.  **Security Scans:** (Brakeman, Dependabot)
4.  **Container Image Builds:** Docker images for the Rails app and Sidekiq worker.
5.  **Deployment:** Pushing images to ECR and updating ECS services.

---

## Contributing

We welcome and encourage contributions from the community to make ZenithLoom even better! Whether it's reporting a bug, suggesting a feature, or submitting code, your input is invaluable.

Please read our detailed [CONTRIBUTING.md](CONTRIBUTING.md) for a comprehensive guide on how to contribute.

### How to Contribute

1.  **Fork the Project:** Start by forking the ZenithLoom repository to your GitHub account.
2.  **Create a Feature Branch:**
    ```bash
    git checkout -b feature/AmazingFeature
    ```
    or for bug fixes:
    ```bash
    git checkout -b bugfix/FixBrokenAuth
    ```
3.  **Make Your Changes:** Implement your feature or fix. Ensure your code adheres to our style guidelines (e.g., RuboCop).
4.  **Write Tests:** Add appropriate tests to cover your changes. This is crucial for maintaining code quality.
5.  **Run All Tests:** Before committing, ensure all tests pass (`bundle exec rspec`).
6.  **Commit Your Changes:**
    ```bash
    git commit -m 'feat: Add some AmazingFeature'
    ```
    Please use Conventional Commits where possible for clear commit history.
7.  **Push to the Branch:**
    ```bash
    git push origin feature/AmazingFeature
    ```
8.  **Open a Pull Request:** Submit a pull request from your feature branch to the `main` branch of the original ZenithLoom repository. Provide a clear and detailed description of your changes.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, please review our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md). We expect all contributors to adhere to these guidelines.

### Reporting Issues

Found a bug or have a feature suggestion? Please open an issue on our [GitHub Issues](https://github.com/zenithloom/e7cp0nm/issues) page.
When reporting a bug, please include:
*   A clear and concise description of the bug.
*   Steps to reproduce the behavior.
*   Expected behavior.
*   Screenshots or error messages, if applicable.
*   Your environment (OS, browser, Ruby/Rails versions).

---

## Future Enhancements & Roadmap

ZenithLoom is continuously evolving. Here's a glimpse of what's on the horizon:

*   **Mobile Applications:** Native iOS and Android applications for an even more streamlined mobile experience.
*   **Augmented Reality (AR) Product Previews:** Integrate AR capabilities for physical goods, allowing users to virtually place items in their own environment before purchase.
*   **Advanced Seller Analytics Dashboard:** Provide deeper insights to sellers on sales trends, customer demographics, and product performance.
*   **Community Forums & Groups:** Dedicated spaces for collectors and artisans to connect, share knowledge, and collaborate.
*   **Gamification & Loyalty Programs:** Introduce elements of gamification for engagement and loyalty rewards for frequent buyers.
*   **AI-Powered Customization Requests:** Facilitate bespoke orders by connecting buyers with artisans through an intelligent matching system.
*   **Multi-vendor Shipping Integrations:** Streamline shipping logistics for sellers by integrating with various carriers and services.
*   **Expanded Blockchain Support:** Explore integration with more blockchain networks and advanced NFT functionalities like fractional ownership.

---

## Support / Contact

If you have questions, need assistance, or just want to chat about ZenithLoom, feel free to reach out:

*   **GitHub Issues:** For bug reports and feature requests.
*   **Email:** support@zenithloom.com (for general inquiries)
*   **Discord:** Join our community on [ZenithLoom Discord Server](https://discord.gg/zenithloom) (link to be added).

---

## License

ZenithLoom is released under the MIT License. You are free to use, modify, and distribute the software, provided you include the original copyright and license notice.

See the [LICENSE](LICENSE.md) file for more details.

---

## Acknowledgements

We extend our sincere gratitude to:

*   **The Ruby on Rails Core Team:** For creating and maintaining such an incredible framework.
*   **All Open Source Contributors:** To the countless gems and libraries that make ZenithLoom possible.
*   **Our Community:** For your invaluable feedback, contributions, and support.

A special shout-out to the internal team behind the E7CP0NM codename for their dedication and vision in bringing ZenithLoom to life.

---

Thank you for your interest in ZenithLoom! We look forward to building the future of curated digital and artisanal commerce together.
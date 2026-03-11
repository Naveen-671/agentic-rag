# Agentic RAG

A modern web application built with Next.js 16, React 19, and TypeScript, featuring the latest App Router architecture and Tailwind CSS for styling.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Development](#development)
- [Building for Production](#building-for-production)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

Agentic RAG is a modern web application designed to leverage the power of Next.js and React to deliver a fast, scalable, and user-friendly experience. Built with the latest technologies and best practices, this project provides a solid foundation for building sophisticated web applications.

## ✨ Features

- **Next.js 16** - Latest version with App Router for optimal performance
- **React 19** - Modern React with improved performance and features
- **TypeScript** - Type-safe development for better code quality
- **Tailwind CSS v4** - Utility-first CSS framework for rapid UI development
- **Dark Mode Support** - Built-in dark/light theme support
- **Optimized Fonts** - Automatic font optimization with Geist font family
- **ESLint** - Code linting for consistent code style
- **Responsive Design** - Mobile-first, fully responsive layouts

## 🛠️ Tech Stack

- **Framework:** [Next.js 16.1.6](https://nextjs.org/)
- **UI Library:** [React 19.2.3](https://react.dev/)
- **Language:** [TypeScript 5](https://www.typescriptlang.org/)
- **Styling:** [Tailwind CSS v4](https://tailwindcss.com/)
- **Code Quality:** [ESLint 9](https://eslint.org/)
- **Package Manager:** npm/yarn/pnpm/bun

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** 20.x or higher
- **npm** / **yarn** / **pnpm** / **bun** (any package manager)

## 🚀 Installation

1. **Clone the repository**

```bash
git clone https://github.com/Naveen-671/agentic-rag.git
cd agentic-rag
```

2. **Install dependencies**

```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

## 💻 Usage

### Development Server

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser to see the application.

The application will automatically reload when you make changes to the code.

### Linting

Run ESLint to check code quality:

```bash
npm run lint
# or
yarn lint
```

## 📁 Project Structure

```
agentic-rag/
├── app/                    # Next.js App Router directory
│   ├── favicon.ico        # Application favicon
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout component
│   └── page.tsx           # Home page component
├── public/                # Static assets
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
├── .gitignore            # Git ignore rules
├── eslint.config.mjs     # ESLint configuration
├── next.config.ts        # Next.js configuration
├── package.json          # Project dependencies and scripts
├── postcss.config.mjs    # PostCSS configuration
├── README.md             # Project documentation
└── tsconfig.json         # TypeScript configuration
```

## 🔧 Development

### Editing Pages

You can start editing the application by modifying:

- `app/page.tsx` - The main home page
- `app/layout.tsx` - The root layout that wraps all pages

The page will auto-update as you edit the file.

### Font Optimization

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load the [Geist](https://vercel.com/font) font family from Vercel.

### Styling

The project uses Tailwind CSS v4 with PostCSS. Global styles are defined in `app/globals.css`.

## 🏗️ Building for Production

Create an optimized production build:

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

### Start Production Server

After building, start the production server:

```bash
npm run start
# or
yarn start
# or
pnpm start
# or
bun start
```

## 🚢 Deployment

### Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Naveen-671/agentic-rag)

### Other Deployment Options

This Next.js application can be deployed to various platforms:

- **Vercel** (Recommended)
- **Netlify**
- **AWS Amplify**
- **Digital Ocean**
- **Self-hosted with Node.js**

Check out the [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📚 Learn More

To learn more about the technologies used in this project:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial
- [React Documentation](https://react.dev/) - learn about React
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - learn about Tailwind CSS
- [TypeScript Documentation](https://www.typescriptlang.org/docs/) - learn about TypeScript

## 📄 License

This project is private and proprietary. All rights reserved.

---

**Built with ❤️ using Next.js and React**

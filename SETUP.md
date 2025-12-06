# Project Setup Guide

This is a **React + TypeScript + Vite** project with **Three.js** for 3D graphics (Gemini Runner game).

## ✅ Prerequisites Check

- ✅ Node.js v22.14.0 (installed)
- ✅ npm 11.2.0 (installed)

## 📦 Step-by-Step Setup

### 1. Install Dependencies

**Status: ✅ Already completed!**

Dependencies have been installed (141 packages).

If you need to reinstall:
```bash
npm install
```

### 2. Configure Environment Variables

Create a `.env.local` file in the project root with your Gemini API key:

```bash
GEMINI_API_KEY=your_api_key_here
```

**How to get your Gemini API key:**
1. Visit [Google AI Studio](https://aistudio.google.com/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the API key and paste it into your `.env.local` file

**Note:** The `.env.local` file is already in `.gitignore`, so it won't be committed to version control.

### 3. Run the Development Server

Start the development server:
```bash
npm run dev
```

The app will be available at:
- **Local:** http://localhost:3000
- **Network:** http://0.0.0.0:3000 (accessible from other devices on your network)

### 4. Build for Production (Optional)

To create a production build:
```bash
npm run build
```

To preview the production build:
```bash
npm run preview
```

## 📁 Project Structure

```
gemini-runner/
├── components/          # React components
│   ├── System/         # System components (Audio)
│   ├── UI/             # UI components (HUD)
│   └── World/          # 3D World components
├── index.tsx           # Entry point
├── App.tsx             # Main app component
├── store.ts            # Zustand state management
├── types.ts            # TypeScript type definitions
├── vite.config.ts      # Vite configuration
└── package.json        # Dependencies and scripts
```

## 🔧 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## 🎮 What is this project?

This is **Gemini Runner**, a 3D endless runner game built with React Three Fiber. Players collect letters to spell "GEMINI" while avoiding obstacles and collecting gems.

## 🐛 Troubleshooting

**Issue:** App won't start or API calls fail
- **Solution:** Make sure `.env.local` exists and contains a valid `GEMINI_API_KEY`

**Issue:** Port 3000 is already in use
- **Solution:** The port is configured in `vite.config.ts`. You can change it or kill the process using port 3000

**Issue:** Dependencies need to be reinstalled
- **Solution:** Delete `node_modules` folder and `package-lock.json`, then run `npm install` again


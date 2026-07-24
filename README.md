import type { Metadata } from "next";
import { Geist, Geist_Mono } from "next/font/google";
import "./globals.css";
import { AuthProvider } from "./context/AuthContext";
import { ThemeProvider } from "./context/ThemeContext";

const geistSans = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin"],
});

const geistMono = Geist_Mono({
  variable: "--font-geist-mono",
  subsets: ["latin"],
});

export const metadata: Metadata = {
  title: "Stencil AI - Generate Art Stencils with AI",
  description: "Create beautiful multi-layer stencil designs using AI",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html
      lang="en"
      className={`${geistSans.variable} ${geistMono.variable} h-full antialiased`}
      suppressHydrationWarning
    >
      <body className="min-h-full flex flex-col bg-white dark:bg-background text-black dark:text-white transition-colors duration-300">
        <ThemeProvider>
          <AuthProvider>{children}</AuthProvider>
        </ThemeProvider>
      </body>
    </html>
  );
}
"use client";

import { useEffect } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "./context/AuthContext";

export default function Home() {
  const router = useRouter();
  const { user, isLoading } = useAuth();

  useEffect(() => {
    if (!isLoading) {
      if (user) {
        router.push("/generator");
      } else {
        router.push("/login");
      }
    }
  }, [user, isLoading, router]);

  return (
    <div className="min-h-screen bg-white dark:bg-background flex items-center justify-center">
      <p className="text-primary-light dark:text-primary text-xl">Loading...</p>
    </div>
  );
}
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "../context/AuthContext";
import { useTheme } from "../context/ThemeContext";
import Link from "next/link";

export default function LoginPage() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [isSignUp, setIsSignUp] = useState(false);
  const [error, setError] = useState("");
  const router = useRouter();
  const { login } = useAuth();
  const { isDark, toggleTheme } = useTheme();

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError("");

    if (!email || !password) {
      setError("Please fill in all fields");
      return;
    }

    if (isSignUp && !name) {
      setError("Name is required for sign up");
      return;
    }

    try {
      await login(email, password, name);
      router.push("/generator");
    } catch (err) {
      setError("Authentication failed");
    }
  };

  return (
    <div className="min-h-screen bg-white dark:bg-background flex items-center justify-center p-4 relative">
      <button
        onClick={toggleTheme}
        className="absolute top-4 right-4 bg-primary-light dark:bg-primary hover:bg-blue-400 dark:hover:bg-primary-dark text-black font-bold py-2 px-4 rounded transition-all"
        title={isDark ? "Switch to Light Mode" : "Switch to Dark Mode"}
      >
        {isDark ? "☀️" : "🌙"}
      </button>
      <div className="max-w-md w-full">
        <div className="bg-gray-50 dark:bg-secondary rounded-lg p-8 border border-primary-light dark:border-primary border-opacity-30">
          <h1 className="text-4xl font-bold text-primary-light dark:text-primary text-center mb-2">
            STENCIL AI
          </h1>
          <p className="text-center text-gray-600 dark:text-secondary-light text-sm mb-8">
            Create stunning multi-layer stencil designs
          </p>

          <form onSubmit={handleSubmit} className="space-y-4">
            {isSignUp && (
              <div>
                <label className="block text-sm font-medium dark:text-white text-gray-700 mb-2">Name</label>
                <input
                  type="text"
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  placeholder="Your name"
                  className="w-full px-4 py-2 dark:bg-secondary-light bg-white dark:border-primary border-primary-light dark:text-white text-gray-900 rounded focus:outline-none focus:ring-2 focus:ring-primary-light dark:focus:ring-primary"
                />
              </div>
            )}

            <div>
              <label className="block text-sm font-medium dark:text-white text-gray-700 mb-2">Email</label>
              <input
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="your@email.com"
                className="w-full px-4 py-2 dark:bg-secondary-light bg-white dark:border-primary border-primary-light dark:text-white text-gray-900 rounded focus:outline-none focus:ring-2 focus:ring-primary-light dark:focus:ring-primary"
              />
            </div>

            <div>
              <label className="block text-sm font-medium dark:text-white text-gray-700 mb-2">Password</label>
              <input
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="••••••••"
                className="w-full px-4 py-2 dark:bg-secondary-light bg-white dark:border-primary border-primary-light dark:text-white text-gray-900 rounded focus:outline-none focus:ring-2 focus:ring-primary-light dark:focus:ring-primary"
              />
            </div>

            {error && <div className="text-red-500 text-sm text-center">{error}</div>}

            <button
              type="submit"
              className="w-full dark:bg-primary bg-primary-light dark:hover:bg-primary-dark hover:bg-blue-400 text-black font-bold py-2 px-4 rounded transition-all"
            >
              {isSignUp ? "Sign Up" : "Sign In"}
            </button>
          </form>

          <div className="mt-6 text-center text-gray-600 dark:text-secondary-light text-sm">
            {isSignUp ? (
              <>
                Already have an account?{" "}
                <button
                  onClick={() => {
                    setIsSignUp(false);
                    setError("");
                  }}
                  className="text-primary-light dark:text-primary hover:text-blue-500 dark:hover:text-primary-dark font-bold"
                >
                  Sign In
                </button>
              </>
            ) : (
              <>
                Don't have an account?{" "}
                <button
                  onClick={() => {
                    setIsSignUp(true);
                    setError("");
                  }}
                  className="text-primary-light dark:text-primary hover:text-blue-500 dark:hover:text-primary-dark font-bold"
                >
                  Sign Up
                </button>
              </>
            )}
          </div>
        </div>

        <p className="text-center text-gray-600 dark:text-secondary-light text-xs mt-6">
          © 2024 Stencil AI. All rights reserved.
        </p>
      </div>
    </div>
  );
}
"use client";

import { useEffect, useState } from "react";
import { useRouter } from "next/navigation";
import { useAuth } from "../context/AuthContext";
import { useTheme } from "../context/ThemeContext";

interface StencilLayer {
  layerNumber: number;
  description: string;
  svgCode: string;
}

interface StencilDesign {
  title: string;
  description: string;
  layers: StencilLayer[];
}

export default function GeneratorPage() {
  const router = useRouter();
  const { user, logout, isLoading } = useAuth();
  const { isDark, toggleTheme } = useTheme();
  const [idea, setIdea] = useState("");
  const [layers, setLayers] = useState(2);
  const [isGenerating, setIsGenerating] = useState(false);
  const [stencil, setStencil] = useState<StencilDesign | null>(null);
  const [error, setError] = useState("");

  useEffect(() => {
    if (!isLoading && !user) {
      router.push("/login");
    }
  }, [user, isLoading, router]);

  const generateStencil = async (e: React.FormEvent) => {
    e.preventDefault();
    setError("");
    setIsGenerating(true);

    try {
      const response = await fetch("/api/generate-stencil", {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
        },
        body: JSON.stringify({
          idea,
          layers,
        }),
      });

      if (!response.ok) {
        throw new Error("Failed to generate stencil");
      }

      const data = await response.json();
      setStencil(data);
    } catch (err) {
      setError("Failed to generate stencil. Please try again.");
      console.error(err);
    } finally {
      setIsGenerating(false);
    }
  };

  const downloadSVG = (layer: StencilLayer) => {
    const element = document.createElement("a");
    element.setAttribute("href", "data:image/svg+xml;charset=utf-8," + encodeURIComponent(layer.svgCode));
    element.setAttribute("download", `stencil-layer-${layer.layerNumber}.svg`);
    element.style.display = "none";
    document.body.appendChild(element);
    element.click();
    document.body.removeChild(element);
  };

  if (isLoading) {
    return (
      <div className="min-h-screen bg-white dark:bg-background flex items-center justify-center">
        <p className="text-primary-light dark:text-primary text-xl">Loading...</p>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-white dark:bg-background">
      {/* Header */}
      <header className="border-b border-primary-light dark:border-primary border-opacity-30 bg-gray-50 dark:bg-secondary">
        <div className="max-w-7xl mx-auto px-4 py-6 flex justify-between items-center">
          <div>
            <h1 className="text-3xl font-bold text-primary-light dark:text-primary">STENCIL AI</h1>
            <p className="text-gray-600 dark:text-secondary-light text-sm">
              Welcome, {user?.name}
            </p>
          </div>
          <div className="flex gap-4">
            <button
              onClick={toggleTheme}
              className="bg-primary-light dark:bg-primary hover:bg-blue-400 dark:hover:bg-primary-dark text-black font-bold py-2 px-4 rounded transition-all"
              title={isDark ? "Switch to Light Mode" : "Switch to Dark Mode"}
            >
              {isDark ? "☀️" : "🌙"}
            </button>
            <button
              onClick={() => {
                logout();
                router.push("/login");
              }}
              className="bg-primary-light dark:bg-primary hover:bg-blue-400 dark:hover:bg-primary-dark text-black font-bold py-2 px-6 rounded transition-all"
            >
              Sign Out
            </button>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 py-8">
        <div className="grid grid-cols-1 lg:grid-cols-2 gap-8">
          {/* Input Section */}
          <div>
            <div className="bg-gray-50 dark:bg-secondary rounded-lg p-8 border border-primary-light dark:border-primary border-opacity-30">
              <h2 className="text-2xl font-bold text-primary-light dark:text-primary mb-6">
                Create Your Stencil
              </h2>

              <form onSubmit={generateStencil} className="space-y-6">
                <div>
                  <label className="block text-sm font-medium dark:text-white text-gray-700 mb-2">
                    Your Art Idea
                  </label>
                  <textarea
                    value={idea}
                    onChange={(e) => setIdea(e.target.value)}
                    placeholder="Describe the art you want to create... (e.g., 'A geometric mountain landscape', 'Abstract waves', 'Dragon face')"
                    className="w-full px-4 py-3 dark:bg-secondary-light bg-white dark:border-primary border-primary-light dark:text-white text-gray-900 rounded focus:outline-none focus:ring-2 focus:ring-primary-light dark:focus:ring-primary min-h-32"
                  />
                </div>

                <div>
                  <label className="block text-sm font-medium dark:text-white text-gray-700 mb-2">
                    Number of Layers
                  </label>
                  <div className="flex gap-4">
                    {[2, 3, 4, 5].map((num) => (
                      <button
                        key={num}
                        type="button"
                        onClick={() => setLayers(num)}
                        className={`px-4 py-2 rounded font-bold transition-all ${
                          layers === num
                            ? "dark:bg-primary bg-primary-light text-black"
                            : "dark:bg-secondary-light bg-gray-200 dark:text-primary text-primary-light dark:border-primary border border-primary-light"
                        }`}
                      >
                        {num} Layers
                      </button>
                    ))}
                  </div>
                </div>

                {error && (
                  <div className="bg-red-100 dark:bg-red-900 dark:bg-opacity-30 border border-red-500 text-red-600 dark:text-red-300 px-4 py-3 rounded">
                    {error}
                  </div>
                )}

                <button
                  type="submit"
                  disabled={!idea || isGenerating}
                  className="w-full dark:bg-primary bg-primary-light dark:hover:bg-primary-dark hover:bg-blue-400 disabled:dark:bg-secondary-light disabled:bg-gray-300 disabled:dark:text-secondary-light disabled:text-gray-500 text-black font-bold py-3 px-4 rounded transition-all text-lg"
                >
                  {isGenerating ? "Generating..." : "Generate Stencil"}
                </button>
              </form>
            </div>
          </div>

          {/* Output Section */}
          <div className="bg-gray-50 dark:bg-secondary rounded-lg p-8 border border-primary-light dark:border-primary border-opacity-30">
            <h2 className="text-2xl font-bold text-primary-light dark:text-primary mb-6">Your Design</h2>

            {!stencil ? (
              <div className="text-center py-12">
                <p className="text-gray-600 dark:text-secondary-light">
                  Your stencil design will appear here...
                </p>
              </div>
            ) : (
              <div className="space-y-6">
                <div>
                  <h3 className="text-xl font-bold text-primary-light dark:text-primary mb-2">
                    {stencil.title}
                  </h3>
                  <p className="text-gray-600 dark:text-secondary-light">{stencil.description}</p>
                </div>

                <div className="space-y-4">
                  {stencil.layers.map((layer) => (
                    <div
                      key={layer.layerNumber}
                      className="border border-primary-light dark:border-primary dark:border-opacity-30 rounded-lg p-4 bg-white dark:bg-secondary-light"
                    >
                      <div className="flex justify-between items-start mb-3">
                        <div>
                          <h4 className="font-bold text-primary-light dark:text-primary">
                            Layer {layer.layerNumber}
                          </h4>
                          <p className="text-sm text-gray-600 dark:text-secondary-light">
                            {layer.description}
                          </p>
                        </div>
                        <button
                          onClick={() => downloadSVG(layer)}
                          className="dark:bg-primary bg-primary-light dark:hover:bg-primary-dark hover:bg-blue-400 text-black font-bold py-1 px-3 rounded text-sm transition-all"
                        >
                          Download
                        </button>
                      </div>

                      {/* Preview */}
                      <div className="dark:bg-black bg-gray-100 rounded border dark:border-primary border-primary-light dark:border-opacity-20 p-4 max-h-48 overflow-auto">
                        <div
                          dangerouslySetInnerHTML={{
                            __html: layer.svgCode,
                          }}
                          className="flex items-center justify-center"
                        />
                      </div>
                    </div>
                  ))}
                </div>

                <button
                  onClick={() => {
                    setStencil(null);
                    setIdea("");
                  }}
                  className="w-full dark:bg-secondary-light bg-gray-200 dark:hover:bg-secondary hover:bg-gray-300 dark:text-primary text-primary-light dark:border-primary border border-primary-light py-2 px-4 rounded transition-all font-bold"
                >
                  Create Another
                </button>
              </div>
            )}
          </div>
        </div>
      </main>
    </div>
  );
}
import { Anthropic } from "@anthropic-ai/sdk";
import { NextRequest, NextResponse } from "next/server";

export const runtime = "nodejs";

export async function POST(request: NextRequest) {
  try {
    const { idea, layers } = await request.json();

    if (!idea || !layers) {
      return NextResponse.json(
        { error: "Missing idea or layers parameter" },
        { status: 400 }
      );
    }

    const client = new Anthropic();

    const prompt = `You are an expert at creating stencil designs for artists.

Given this art idea: "${idea}"

Create a ${layers}-layer stencil design. For each layer, provide:
1. A detailed description of what should be cut/removed for that layer
2. SVG code that represents that layer (use black (#000000) for the stencil parts)

Return the response in this exact JSON format:
{
  "title": "Short creative title",
  "description": "Brief overall description",
  "layers": [
    {
      "layerNumber": 1,
      "description": "What this layer represents",
      "svgCode": "<svg viewBox=\"0 0 400 400\" xmlns=\"http://www.w3.org/2000/svg\">...</svg>"
    }
  ]
}

Make sure:
- Each SVG is a complete, valid SVG element
- SVG viewBox is 400x400
- Use only black (#000000) for the design areas
- Designs are artistic and clear for stenciling`;

    const message = await client.messages.create({
      model: "claude-3-5-sonnet-20241022",
      max_tokens: 4096,
      messages: [
        {
          role: "user",
          content: prompt,
        },
      ],
    });

    const responseText =
      message.content[0].type === "text" ? message.content[0].text : "";

    // Parse JSON from response
    const jsonMatch = responseText.match(/\{[\s\S]*\}/);
    if (!jsonMatch) {
      return NextResponse.json(
        { error: "Failed to parse stencil design" },
        { status: 500 }
      );
    }

    const stencilData = JSON.parse(jsonMatch[0]);

    return NextResponse.json(stencilData);
  } catch (error) {
    console.error("Error generating stencil:", error);
    return NextResponse.json(
      { error: "Failed to generate stencil design" },
      { status: 500 }
    );
  }
}
"use client";

import React, {
  createContext,
  useContext,
  useEffect,
  useState,
  ReactNode,
} from "react";

interface User {
  id: string;
  email: string;
  name: string;
}

interface AuthContextType {
  user: User | null;
  isLoading: boolean;
  login: (email: string, password: string, name?: string) => Promise<void>;
  logout: () => void;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const savedUser = localStorage.getItem("stencil_user");
    if (savedUser) {
      setUser(JSON.parse(savedUser));
    }
    setIsLoading(false);
  }, []);

  const login = async (email: string, password: string, name?: string) => {
    const newUser: User = {
      id: Math.random().toString(36).substr(2, 9),
      email,
      name: name || email.split("@")[0],
    };
    setUser(newUser);
    localStorage.setItem("stencil_user", JSON.stringify(newUser));
  };

  const logout = () => {
    setUser(null);
    localStorage.removeItem("stencil_user");
  };

  return (
    <AuthContext.Provider value={{ user, isLoading, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (context === undefined) {
    throw new Error("useAuth must be used within an AuthProvider");
  }
  return context;
}
"use client";

import React, {
  createContext,
  useContext,
  useEffect,
  useState,
  ReactNode,
} from "react";

interface ThemeContextType {
  isDark: boolean;
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextType | undefined>(undefined);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [isDark, setIsDark] = useState(true);
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    const savedTheme = localStorage.getItem("theme-preference");
    if (savedTheme) {
      const dark = savedTheme === "dark";
      setIsDark(dark);
      applyTheme(dark);
    } else {
      const prefersDark = window.matchMedia(
        "(prefers-color-scheme: dark)"
      ).matches;
      setIsDark(prefersDark);
      applyTheme(prefersDark);
    }
    setMounted(true);
  }, []);

  const applyTheme = (dark: boolean) => {
    if (dark) {
      document.documentElement.classList.add("dark");
    } else {
      document.documentElement.classList.remove("dark");
    }
  };

  const toggleTheme = () => {
    const newIsDark = !isDark;
    setIsDark(newIsDark);
    localStorage.setItem("theme-preference", newIsDark ? "dark" : "light");
    applyTheme(newIsDark);
  };

  if (!mounted) {
    return <>{children}</>;
  }

  return (
    <ThemeContext.Provider value={{ isDark, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (context === undefined) {
    throw new Error("useTheme must be used within a ThemeProvider");
  }
  return context;
}
@import "tailwindcss";

:root {
  --primary-green: #00ff41;
  --primary-green-dark: #00cc33;
  --primary-blue: #7dd3fc;
  --primary-blue-dark: #0ea5e9;
}

html {
  color-scheme: light dark;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  transition: background-color 0.3s ease, color 0.3s ease;
}

a {
  transition: color 0.3s ease;
}

button,
input,
textarea {
  transition: all 0.3s ease;
}

input,
textarea {
  border-radius: 4px;
}
import type { Config } from "tailwindcss";

const config: Config = {
  content: [
    "./pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./components/**/*.{js,ts,jsx,tsx,mdx}",
    "./app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: "#00ff41",
        "primary-dark": "#00cc33",
        "primary-light": "#7dd3fc",
        secondary: "#1a1a1a",
        "secondary-light": "#2d2d2d",
        "secondary-dark": "#f8f8f8",
        "secondary-light-mode": "#e5e7eb",
        accent: "#00ff41",
        background: "#0a0a0a",
        "background-light": "#ffffff",
      },
    },
  },
  darkMode: "class",
  plugins: [],
};
export default config;
{
  "name": "stencil-ai",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.114.0",
    "next": "16.2.11",
    "react": "19.2.4",
    "react-dom": "19.2.4"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4",
    "@types/node": "^20",
    "@types/react": "^19",
    "@types/react-dom": "^19",
    "eslint": "^9",
    "eslint-config-next": "16.2.11",
    "tailwindcss": "^4",
    "typescript": "^5"
  }
}

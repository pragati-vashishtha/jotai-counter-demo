# Jotai State Management Demo

A simple React application demonstrating global state management using Jotai atoms.

## Features

- Create a shared counter state using a Jotai atom.
- Read shared state from multiple React components.
- Update the counter using atom-based state updates.
- Demonstrate lightweight state sharing without prop drilling.

## Technology Stack

- React 18
- JavaScript
- Jotai
- Create React App

## How It Works

The application defines a counter atom and uses it across separate components.

- `Count` reads the shared counter value.
- `CountIncreaser` updates the shared value.
- Both components stay synchronised through the shared atom.

## Getting Started

```bash
npm install
npm start
```

Open:

http://localhost:3000

## Project Focus

Demonstrates component communication, shared application state, and basic Jotai state management in React.

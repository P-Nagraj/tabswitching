# Projects Showcase App

A responsive React.js application that showcases projects categorized into Static, Responsive, and Dynamic sections using interactive tab switching.

## 🚀 Features

- Dynamic Tab Switching
- Project Filtering Based on Category
- Responsive Design
- Reusable React Components
- State Management Using Class Components
- Interactive User Interface
- Mobile and Desktop Friendly Layout

## 🛠️ Tech Stack

- React.js
- JavaScript (ES6+)
- HTML5
- CSS3

## 📂 Project Structure

src
├── components
│ ├── Header
│ ├── TabItem
│ └── ProjectItem
├── App.js
├── App.css
└── index.js

## 📋 Categories

### Static Projects

- Music Page
- Tourism Website
- Advanced Technologies

### Responsive Projects

- VR Website
- Food Munch
- Portfolio

### Dynamic Projects

- Speed Typing Test
- Random Joke Page
- Sizing An Image

## ⚙️ How It Works

1. The application maintains the active tab in component state.

```javascript
state = {
  activeTabId: tabsList[0].tabId,
}
```

2. When a user clicks a tab, the state updates.

```javascript
updateActiveTabId = tabId => {
  this.setState({activeTabId: tabId})
}
```

3. Projects are filtered dynamically using the selected category.

```javascript
const filteredProjects = projectsList.filter(
  eachProjectItem => eachProjectItem.category === activeTabId
)
```

4. React re-renders the UI and displays only the relevant projects.

## 📸 Application Preview

### Static Tab

Displays:

- Music Page
- Tourism Website
- Advanced Technologies

### Responsive Tab

Displays:

- VR Website
- Food Munch
- Portfolio

### Dynamic Tab

Displays:

- Speed Typing Test
- Random Joke Page
- Sizing An Image

## 🎯 Concepts Practiced

- React Class Components
- State Management
- Props
- Event Handling
- Conditional Rendering
- Array Methods (map, filter)
- Responsive Design
- Component-Based Architecture
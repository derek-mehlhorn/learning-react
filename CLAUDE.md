# CLAUDE.md - AI Assistant Documentation

## Repository Overview

This is a **learning-react** repository containing educational React code examples. It's designed as a learning resource demonstrating fundamental React concepts through simple, self-contained examples.

### Purpose
- Educational repository for learning React fundamentals
- Contains standalone examples that demonstrate specific React patterns
- Examples are meant to run in browser-based React playgrounds (like CodePen, JSFiddle, or similar environments)
- No build system or package.json - these are pure React examples

## Codebase Structure

```
learning-react/
├── Component-basics.js    # Basic component patterns and state management
├── Data-basics.js         # Data fetching, forms, and list rendering
└── README.md              # Simple project description
```

### File Descriptions

#### Component-basics.js
**Purpose**: Demonstrates fundamental React component patterns

**Key Concepts Covered**:
- Class Components (Button component at lines 2-14)
- Function Components (Result component at lines 17-21)
- State management with `this.state` (line 26)
- Props passing and handling (lines 4, 10, 37-39)
- Event handling with callbacks (lines 3-5, 28-32)
- Parent-child component communication

**Architecture Pattern**: Parent component (App) manages shared state, child components (Button, Result) are presentational and trigger state updates through callbacks.

#### Data-basics.js
**Purpose**: Demonstrates data handling and external API integration

**Key Concepts Covered**:
- Functional components with spread operators (Card at lines 1-11)
- List rendering with `.map()` (CardList at lines 13-19, line 16)
- Class components with constructors (Form at lines 21-51)
- Controlled form inputs (lines 43-46)
- External API calls using axios (lines 33-37)
- State initialization and updates (lines 24, 61-63)
- Event handling (handleChange at lines 27-29, handleSubmit at lines 31-38)
- Callback props for parent-child communication (line 35)

**Architecture Pattern**:
- Form component fetches GitHub user data via API
- Parent App component maintains array of user data
- CardList component renders the data using spread operators for prop passing

**Note**: The `addUser` function at lines 60-64 uses `.push()` which mutates state directly - this is NOT a recommended React pattern but appears to be part of the learning progression.

## Development Conventions

### Code Style
- **Component Types**: Mix of class components and function components (pre-hooks era)
- **Indentation**: Tabs (not spaces)
- **State Management**: Class-based state using `this.state` and `this.setState`
- **Prop Passing**: Both explicit prop enumeration and spread operators (`{...card}`)
- **Event Handlers**: Arrow functions as class properties (e.g., `handleClick = () => {}`)

### React Patterns Used

1. **Controlled Components**: Input values tied to component state (Data-basics.js:43-46)
2. **Lifting State Up**: Parent components manage shared state
3. **Props Callbacks**: Child components communicate with parents through function props
4. **Conditional Rendering**: Using state to drive UI updates
5. **List Rendering**: Using `.map()` with components

### Naming Conventions
- **Components**: PascalCase (Button, Card, CardList, Form, App)
- **Event Handlers**: camelCase with `handle` prefix (handleClick, handleSubmit, handleChange)
- **Callback Props**: Descriptive names (onClickFunc, callback)
- **State Properties**: Lowercase, descriptive (count, username, data)

## Git Workflow

### Recent Development History
Based on git log, the repository has evolved through these learning stages:

1. **cb5504d**: Simplified prop passing using spread operators
2. **0673a59**: Moved data fetching to Form component, introduced axios
3. **4eb87cc**: Restored controlled input pattern (state-driven values)
4. **8139c84**: Experimented with refs for input access
5. **eeb8c96**: Implemented API fetching to retrieve and display data

### Branch Strategy
- Development occurs on feature branches following pattern: `claude/<description>-<sessionId>`
- Current working branch: `claude/add-claude-documentation-oHtCP`

## AI Assistant Guidelines

### When Working with This Repository

1. **Preserve Learning Intent**
   - This is educational code - prioritize clarity over optimization
   - Examples should remain self-contained and simple
   - Don't refactor to modern patterns (hooks, functional components) unless explicitly requested
   - Code demonstrates learning progression, not production best practices

2. **Code Style Consistency**
   - Maintain tab indentation
   - Keep arrow function class properties style
   - Preserve the mix of class/function components
   - Follow existing naming conventions

3. **Making Changes**
   - Read existing files before suggesting modifications
   - Maintain the standalone nature of each example file
   - Keep examples compatible with browser-based React playgrounds
   - Don't introduce dependencies (no package.json, no build tools)

4. **Common Tasks**

   **Adding New Examples**:
   - Create new `.js` files with descriptive names
   - Include comments explaining concepts
   - Ensure code is self-contained
   - Follow existing component patterns

   **Updating Examples**:
   - Maintain backwards compatibility with the learning progression
   - Add comments to explain new concepts
   - Keep the incremental learning approach

   **Bug Fixes**:
   - Fix actual errors, but preserve intentional learning examples
   - Note: Some patterns (like direct state mutation in Data-basics.js:62) may be intentionally showing what NOT to do

5. **Dependencies & Environment**
   - Assumes React and ReactDOM are globally available
   - Data-basics.js requires axios to be globally available
   - Code targets browser environments with a `mountNode` element
   - No transpilation - uses ES6 features supported in modern browsers

6. **Testing Changes**
   - Examples should be testable in browser-based React playgrounds
   - Verify component rendering logic
   - Check prop flow and state updates
   - Ensure API calls handle responses correctly

### Git Operations

**Committing**:
- Use descriptive commit messages that explain what concept is being demonstrated
- Follow the existing pattern visible in git history
- Commits should represent learning milestones

**Pushing**:
- Always push to the designated feature branch
- Use: `git push -u origin claude/add-claude-documentation-oHtCP`
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures

**Branch Requirements**:
- Feature branches must start with `claude/` and end with session ID
- Never push to other branches without explicit permission

## Common Patterns Reference

### Class Component with State
```javascript
class App extends React.Component {
  state = { count: 0 };

  updateState = (value) => {
    this.setState(prevState => ({
      count: prevState.count + value
    }));
  };

  render() {
    return <div>{this.state.count}</div>;
  }
}
```

### Function Component with Props
```javascript
const Component = (props) => {
  return <div>{props.value}</div>;
};
```

### Controlled Input
```javascript
<input
  type="text"
  value={this.state.inputValue}
  onChange={this.handleChange}
/>
```

### List Rendering
```javascript
{items.map(item => <Component key={item.id} {...item} />)}
```

## Known Patterns & Anti-Patterns

### Intentional Learning Examples
- **Direct state mutation** (Data-basics.js:62): Uses `.push()` on state array - demonstrates what NOT to do
- **Constructor-based state** (Data-basics.js:22-25): Shows older pattern before class property syntax
- **Mixed component styles**: Demonstrates evolution from class to function components

### Best Practices Shown
- Event handler naming with `handle` prefix
- Preventing default form submission (Data-basics.js:32)
- Using `prevState` in setState callbacks (Component-basics.js:29-31)
- Spreading props for cleaner prop passing (Data-basics.js:16)

## Questions & Support

When unsure about changes:
- Check git history to understand the learning progression
- Preserve the educational nature of the code
- Keep examples simple and self-contained
- Ask for clarification if a change might affect the learning intent

## Version Information

- **React Version**: Not specified, but uses class component patterns (likely React 16.x era)
- **No Build System**: Pure JavaScript, no JSX compilation needed for playground environments
- **Browser Compatibility**: Modern ES6+ features expected

---

**Last Updated**: 2026-01-06
**Repository**: learning-react
**Maintained By**: derek-mehlhorn

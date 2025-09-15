# oddball-code-challenge-repo-1757938084570-test-frontend-developer

# Coding Challenge

## Problem Description
Hello Alex! This coding challenge is for the Frontend Developer position you are applying for. In this task, you will create a simple React application that displays a list of users, allows adding a new user, and implements basic testing. The challenge will test your skills in React, TypeScript, modern CSS, and your ability to write clean, testable code.

## Requirements
1. Create a user list that displays user names and email addresses.
2. Implement a form to add a new user with fields for name and email.
3. Validate that both fields are filled before allowing submission.
4. Style the application using modern CSS techniques.
5. Write unit tests for the components using Jest.

## Technical Specifications  
- Use React and TypeScript for the application.
- The application should be structured in a way that is easy to maintain and extend.
- Use functional components and hooks (e.g., useState, useEffect).
- Ensure your CSS is clean and follows best practices.
- Include at least two unit tests for your components.

## Starter Files

### File 1: `UserList.tsx`
```typescript
import React from 'react';

interface User {
  name: string;
  email: string;
}

interface UserListProps {
  users: User[];
}

const UserList: React.FC<UserListProps> = ({ users }) => {
  return (
    <div>
      <h2>User List</h2>
      <ul>
        {users.map((user, index) => (
          <li key={index}>
            {user.name} - {user.email}
          </li>
        ))}
      </ul>
    </div>
  );
};

export default UserList;
```

### File 2: `UserForm.tsx`  
```typescript
import React, { useState } from 'react';

interface UserFormProps {
  onAddUser: (name: string, email: string) => void;
}

const UserForm: React.FC<UserFormProps> = ({ onAddUser }) => {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');

  const handleSubmit = (event: React.FormEvent) => {
    event.preventDefault();
    if (name && email) {
      onAddUser(name, email);
      setName('');
      setEmail('');
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        placeholder="Name"
        value={name}
        onChange={(e) => setName(e.target.value)}
      />
      <input
        type="email"
        placeholder="Email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit">Add User</button>
    </form>
  );
};

export default UserForm;
```

### File 3: `App.tsx`
```typescript
import React, { useState } from 'react';
import UserList from './UserList';
import UserForm from './UserForm';
import './App.css';

const App: React.FC = () => {
  const [users, setUsers] = useState<{ name: string; email: string }[]>([]);

  const addUser = (name: string, email: string) => {
    setUsers((prevUsers) => [...prevUsers, { name, email }]);
  };

  return (
    <div className="app">
      <h1>User Management</h1>
      <UserForm onAddUser={addUser} />
      <UserList users={users} />
    </div>
  );
};

export default App;
```

## Sample Data (if applicable)
You can use the following sample user data for testing:

```json
[
  {
    "name": "John Doe",
    "email": "john.doe@example.com"
  },
  {
    "name": "Jane Smith",
    "email": "jane.smith@example.com"
  }
]
```

## Evaluation Criteria
- Correctness: Does the application function as intended?
- Code Quality: Is the code clean, readable, and maintainable?
- Testing: Are the unit tests well structured and do they cover the main functionalities?
- CSS: Is the styling modern and does it follow best practices?

## Submission Instructions
Please zip your project files and submit them in a single compressed file. Ensure that your project includes the `package.json` file and instructions on how to run the application. Use TypeScript for your React components, and ensure all tests can be run using Jest.
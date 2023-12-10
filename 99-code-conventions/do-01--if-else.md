# ALWAYS Convert ‘if else’ into a fail fast ‘if’ statements.

### Scenario: User Authentication
Without fail fast (Using 'if else'):

In a typical user authentication function, you might check various conditions using 'if else' statements.

```typescript
function authenticateUser(username: string, password: string): boolean {
    if (isValidUsername(username)) {
        if (isValidPassword(password)) {
            // Logic for successful authentication
            return true;
        } else {
            // Logic for invalid password
            return false;
        }
    } else {
        // Logic for invalid username
        return false;
    }
}
```
---
With Fail Fast:

Refactoring the function to use early return statements makes the code more readable and maintainable.

```typescript
function authenticateUser(username: string, password: string): boolean {
    if (!isValidUsername(username)) {
        return false; // Logic for invalid username
    }

    if (!isValidPassword(password)) {
        return false; // Logic for invalid password
    }

    // Logic for successful authentication
    return true;
}
```

In this refactored version, the function immediately exits ("fails fast") when a condition is not met. This approach reduces nesting and makes the code more straightforward and easier to understand.

Benefits of Early Return (Fail Fast):

#### Improves Readability: 
Reduces nested structures, making the code easier to read and understand.

#### Enhances Maintainability: 
Makes it easier to modify or debug the code, as each condition is handled separately and clearly.

#### Reduces Complexity: 
Helps in keeping functions concise and focused on a single task.

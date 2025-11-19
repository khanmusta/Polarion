# CLAUDE.md - AI Assistant Guide for Polarion Repository

Last Updated: 2025-11-19

## Repository Overview

This is a minimal Java code repository used for Polarion work item tracking and demonstration purposes. The repository contains Java code examples with integrated Polarion work item annotations.

**Repository**: khanmusta/Polarion
**Primary Language**: Java
**Build System**: None (no build configuration files present)
**Testing Framework**: None configured

## Repository Structure

```
Polarion/
├── code              # Small Java code snippet (128 bytes)
├── code2.java        # ArrayExamples class with array manipulation methods
└── CLAUDE.md         # This file
```

### File Descriptions

#### `code`
- Contains a single Java method snippet: `getAuthor()`
- Demonstrates Polarion work item annotation format
- Example of minimal code with work item reference

#### `code2.java`
- Full Java class: `ArrayExamples`
- Contains various array manipulation methods:
  - `findMin()` - Find minimum element in array
  - `badResize()` / `goodResize()` - Array resizing examples
  - `findAndPrintPairs()` - Find pairs that sum to target
  - `bubblesort()` - Bubble sort implementation
  - `showList()` - Display array contents
  - `isAscending()` - Verify array is sorted
- Demonstrates Java assertions for preconditions and postconditions
- Contains Polarion work item annotations

## Key Conventions

### 1. Polarion Work Item Annotations

This repository uses special annotations to link code to Polarion work items:

**Declaration Annotation** (for documenting which work item a piece of code relates to):
```java
/**
 * @wi drivepilot/DP-XXX Description of work item
 */
```

**Implementation Annotation** (for marking code that implements a work item):
```java
/* @wi.implements drivepilot/DP-XXX */
```

**Work Item Format**:
- Project prefix: `drivepilot/`
- Work item ID format: `DP-XXX` (where XXX is a number)
- Examples from codebase:
  - `DP-346`: Returns author of this book
  - `DP-440`: Implementation marker
  - `DP-345`, `DP-538`, `DP-477`: Other work items

### 2. Git Commit Conventions

- **Commit messages**: Use work item IDs as commit messages (e.g., "DP-346", "DP-440")
- **Alternative format**: "Update [filename]" for minor changes
- **Commit frequency**: Regular commits for each change or work item

Recent commit patterns:
```
e3b3edd DP-346
349b4c4 DP-345
7d31ebd DP-440
5696f81 Update code2.java
5ae3fb2 Update code
```

### 3. Branch Naming Conventions

- **Claude branches**: Prefix with `claude/` followed by session identifier
- Example: `claude/claude-md-mi659b4bxzm2r80r-01BcDzKLc2ZHWv4VaTwvMUVn`
- Work on feature branches, not directly on main/master

### 4. Java Code Conventions

#### Assertions
Use Java assertions for preconditions and postconditions:

```java
// Precondition assertion
public static int findMin(int[] list) {
    assert list != null && list.length > 0 : "failed precondition";
    // method implementation
}

// Postcondition assertion
assert isAscending(list);
```

#### Documentation Comments
- Use JavaDoc-style comments: `/** */`
- Include Polarion annotations in documentation
- Document preconditions and postconditions in comments

#### Code Style
- **Indentation**: Tab-based indentation
- **Braces**: Opening brace on same line for control structures
- **Spacing**: Space after keywords (if, for, while)
- **Naming**: camelCase for methods, variables

## Development Workflow

### Making Changes

1. **Check current branch**
   ```bash
   git branch
   ```
   Ensure you're on the correct Claude branch

2. **Make code changes**
   - Edit `code` or `code2.java` as needed
   - Add Polarion work item annotations
   - Use proper Java conventions

3. **Add work item annotations**
   ```java
   /**
    * @wi drivepilot/DP-XXX Description
    */
   ```

4. **Commit changes**
   ```bash
   git add .
   git commit -m "DP-XXX"
   ```
   Or:
   ```bash
   git commit -m "Update [filename]"
   ```

5. **Push to remote**
   ```bash
   git push -u origin claude/[branch-name]
   ```
   **Important**: Branch must start with `claude/` and match session ID to avoid 403 errors

6. **Retry logic for network issues**
   If push fails due to network errors, retry up to 4 times with exponential backoff:
   - 1st retry: wait 2 seconds
   - 2nd retry: wait 4 seconds
   - 3rd retry: wait 8 seconds
   - 4th retry: wait 16 seconds

### Working with Work Items

1. **Identify work item**: Get work item ID from Polarion (format: DP-XXX)
2. **Add annotation**: Include `@wi` or `@wi.implements` annotation
3. **Implement changes**: Write code according to work item requirements
4. **Commit with work item ID**: Use work item ID in commit message
5. **Track in Polarion**: Work item annotations link code to Polarion

## AI Assistant Guidelines

### When Analyzing This Repository

1. **Understand the context**: This is a Polarion-integrated Java repository
2. **Check for work item annotations**: Always look for `@wi` and `@wi.implements` tags
3. **Follow Java conventions**: Use assertions, proper documentation
4. **Maintain simplicity**: This is a minimal repo - don't overcomplicate

### When Making Changes

1. **Preserve work item annotations**: Don't remove existing `@wi` tags
2. **Add new annotations**: Include work item references for new code
3. **Follow existing patterns**: Match the style of existing code
4. **Use proper commit messages**: Reference work item IDs
5. **Test assertions**: Ensure preconditions/postconditions are valid

### When Creating New Code

1. **Add documentation**: Include JavaDoc comments
2. **Add work item annotation**: Use `@wi drivepilot/DP-XXX` format
3. **Use assertions**: Add precondition/postcondition checks
4. **Follow style**: Tab indentation, existing naming conventions
5. **Keep it simple**: Match the minimal nature of the repository

### Common Tasks

#### Adding a New Method
```java
/**
 * @wi drivepilot/DP-XXX Method description
 * pre: [preconditions]
 * post: [postconditions]
 */
public static ReturnType methodName(ParamType param) {
    assert [precondition] : "failed precondition";

    // Implementation

    assert [postcondition];
    return result;
}
```

#### Implementing a Work Item
```java
/* @wi.implements drivepilot/DP-XXX */

// Implementation code here
```

#### Fixing a Bug
1. Identify the work item ID
2. Add implementation annotation if needed
3. Fix the bug
4. Commit with: `git commit -m "DP-XXX"`

## Known Issues and Notes

### Code Issues Found

1. **code2.java:39** - `findMin()` returns `list` instead of `indexOfMin`
   - Should return: `return indexOfMin;`
   - Currently returns: `return list;` (type error)

2. **code2.java:117** - Assertion condition may be incorrect
   - Asserts `(j > 0)` but j starts at 0
   - May cause assertion failures on first iteration

3. **Missing semicolon in code file**
   - Line 7: `return this.author` missing semicolon

### Repository Characteristics

- **No build system**: No Maven, Gradle, or other build configuration
- **No tests**: No JUnit or other test framework setup
- **No CI/CD**: No GitHub Actions, Jenkins, or other CI configuration
- **Minimal dependencies**: No external libraries or frameworks
- **Educational purpose**: Appears to be for demonstration/learning

## Tools and Environment

### Required Tools
- Java Development Kit (JDK) - version not specified
- Git
- Text editor or IDE (IntelliJ IDEA, Eclipse, VS Code, etc.)

### Optional Tools
- Polarion ALM for work item management
- Java assertion enabled runtime: `java -ea ClassName`

## References

- **Git Remote**: `http://local_proxy@127.0.0.1:59413/git/khanmusta/Polarion`
- **Work Item Project**: drivepilot
- **Work Item Format**: DP-XXX

## Troubleshooting

### Push Returns 403 Error
- Ensure branch name starts with `claude/`
- Verify branch name matches session ID
- Check network connectivity

### Java Compilation Errors
- Check for missing semicolons
- Verify return types match method signatures
- Enable assertions with `-ea` flag when running

### Work Item Annotations Not Recognized
- Verify format: `@wi drivepilot/DP-XXX`
- Check for typos in annotation syntax
- Ensure annotations are in JavaDoc comments

## Future Improvements

Potential enhancements for AI assistants to consider:

1. **Add build system**: Maven or Gradle configuration
2. **Add unit tests**: JUnit tests for ArrayExamples methods
3. **Fix existing bugs**: Address the known issues listed above
4. **Add CI/CD**: Automated testing and deployment
5. **Add README.md**: User-facing documentation
6. **Add .gitignore**: Properly ignore build artifacts
7. **Add documentation**: JavaDoc generation setup
8. **Code quality tools**: Checkstyle, SpotBugs, PMD integration

---

*This file was generated by Claude AI Assistant on 2025-11-19*
*For questions or updates, please refer to the repository maintainer*

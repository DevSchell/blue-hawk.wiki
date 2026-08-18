<h1><span>Branch and Commit Guidelines</span></h1><h2><span>Branch Information</span></h2><p class="isSelectedEnd"><span>Each feature, bug fix, or documentation change should have its own branch. Avoid developing directly on </span><code dir="ltr"><span>main</span></code><span>.</span></p><h3><span>Workflow</span></h3><ol data-spread="false" start="1"><li><span>Create your branch from the latest </span><code dir="ltr"><span>rs_</span></code><span> branch for the current month.</span></li><li><span>Develop only the related feature or change.</span></li><li><span>Push your changes and open a Pull Request.</span></li><li><span>Merge after review and approval.</span></li></ol><h3><span>Branch Naming</span></h3><p class="isSelectedEnd"><span>Use clear and descriptive names:</span></p><pre dir="ltr"><code dir="ltr"><span>feature/user-authentication
feature/shopping-cart
fix/login-error
docs/api-guide
refactor/database-service</span></code></pre><h3><span>Why Use Separate Branches?</span></h3><ul data-spread="false"><li><span>Keeps changes isolated.</span></li><li><span>Allows multiple developers to work simultaneously.</span></li><li><span>Makes code reviews easier.</span></li><li><span>Keeps the main codebase stable.</span></li><li><span>Makes reverting changes safer and simpler.</span></li></ul><div contenteditable="false"><hr></div><h2><span>Commit Information</span></h2><p class="isSelectedEnd"><span>Use clear and consistent commit messages following this format:</span></p><pre dir="ltr"><code dir="ltr"><span>type(scope): description</span></code></pre><p class="isSelectedEnd"><span>Example:</span></p><pre dir="ltr"><code dir="ltr"><span>feat(auth): add JWT authentication
fix(login): handle invalid credentials
docs(api): update authentication documentation</span></code></pre><h3><span>Common Commit Types</span></h3>
Type | Usage
-- | --
feat() | Add a new feature
fix() | Fix a bug
docs() | Update documentation
refactor() | Improve code without changing behavior
test() | Add or update tests
chore() | Perform maintenance tasks
style() | Apply formatting changes
perf() | Improve performance
build() | Update build or dependencies
ci() | Update CI/CD workflows

<h3><span>Example</span></h3><pre dir="ltr"><code dir="ltr"><span>Branch:
feature/user-authentication

Commits:
feat(auth): add user registration
feat(auth): implement password hashing
test(auth): add registration tests
docs(auth): document registration endpoint</span></code></pre><p><span>Using separate branches and consistent commit messages keeps the project organized, improves collaboration, and makes the codebase easier to maintain.</span></p>
In order not to commit `.xcodeproj` files (and thus preventing any merge conflicts that often arise in them) we use [tuist](https://github.com/tuist/tuist).

It also helps us to declare our project settings in code which is much more clearer - and it is also readable in diff (unless you are a fluent reader of `.pbxproj` :smirk:)

When you first start working with a given project, run:
```bash
tuist up
```

Then run:
```bash
tuist generate
```

This will often have to be run when changing branches to regenerate the project structure.

You can customize settings in `Project.swift` or change what the template offers in `Tuist/ProjectDescriptionHelpers/Project+Templates.swift`

This task becomes quite easy when you run:
```bash
tuist edit
```

---

Continue to [[Dependency management]] ➡️
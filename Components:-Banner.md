# Banner

The banner is an orange panel which tells the user something important. 

You can see an example of it on this page: [Service Standards - 2. Solve a whole problem for users](https://apply-the-service-standard.education.gov.uk/service-standard/2-solve-a-whole-problem-for-users.html)

## How to use it

Place the code snippet immediately after the H1 of the page, leave an empty line before and after to improve readability of the code.

### Code

The ruby extension accepts 2 parameters, ```title``` and ```content```

```ruby
<%= banner_panel("title","HTML content") %>
```

Example:



```md
# The page title

<%= banner_panel("You'll be assessed on this", "You'll be asked to demonstrate how you meet this at <a href='#'>service assessments</a>") %>

The page body
```

## When to use it

When you need to display something important about the page that the user needs to be aware of. 

Only use 1 per page.

## When not to use it

- Don't use for general content which doesn't bring importance to the page.
- Don't repeat page content in the panel
- Don't use it to display legal warning, use the [warning]() component instead.


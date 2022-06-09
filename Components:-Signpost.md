# Signpost link

A stylized link which includes an arrow in a circle at the front. Used as a call to action.

![Screenshot of the signpost link component](https://github.com/DFE-Digital/apply-service-standard-in-dfe/blob/main/source/images/signpost.png)

## When to use it

When you want to encourage a click through to another resource related to the topic.

## How to use it

You can use multiple of these on a page, for example:

![Screenshot of the signpost link component as group of 3](https://github.com/DFE-Digital/apply-service-standard-in-dfe/blob/main/source/images/listofsignposts.png)

Leave an empty line before and after to improve readability of the code.

### Code

The ruby extension accepts 3 parameters, ```full url```, ```link text```, ```boolean```

The 3rd parameter is a boolean (true or false) and sets whether the link should open in a new tab. If true, additional attributes of ```target="_blank" rel="noopener noreferrer"``` are added to the link.

```ruby
<%= signpost_link("https://url", "Link text", true)%>
```

## When not to use it

- Don't use for general links in content
- Don't use for linking to case studies or examples, use the [Example panel](https://github.com/DFE-Digital/apply-service-standard-in-dfe/wiki/Components:-Example) component instead.
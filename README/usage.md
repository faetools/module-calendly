Import the module in the site's configuration:

```yaml
module:
  imports:
    - path: github.com/faetools/module-calendly
```

Then give the shortcode the address of a scheduling page:

```go-html-template
{{< calendly "https://calendly.com/your-name/your-event" >}}
```

It loads Calendly's script from calendly.com on the pages that use it, and only there. The address may also be named, as in `url="https://…"`. The build fails without one.

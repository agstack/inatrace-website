# inatrace-website

The public website for [INATrace](https://github.com/agstack/inatrace), the open-source
traceability platform for agricultural supply chains.

It is a single static page, `index.html`, with no build step: styles, scripts and images
(base64) are inline. Sections are switched client-side (`#home`, `#about`, `#workflows`,
`#access`, `#support`, `#build`), and an EN/FR switch translates the page in place from the
`inatraceFrench` dictionary in the page's script. Any new text needs an entry there.

## Preview

```bash
python3 -m http.server 8000    # http://localhost:8000/
```

Opening `index.html` directly in a browser also works.

## Links

- Documentation: <https://docs.agstack.org/inatrace/>, from [agstack/docs](https://github.com/agstack/docs)
- Code: <https://github.com/agstack/inatrace>

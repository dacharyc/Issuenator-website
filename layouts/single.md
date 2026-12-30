{{ with .Title }}# {{ . }}{{ end }}
{{ with .Description }}
> {{ . }}
{{ end }}
[Docs index]({{ "llms.txt" | absURL }})

{{ partial "markdown-content.md" . }}

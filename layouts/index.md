# {{ .Site.Title }}
{{ with .Description }}
> {{ . }}
{{ end }}
[Docs index]({{ "llms.txt" | absURL }})

{{ partial "markdown-content.md" . }}
## Pages
{{ range .Site.Menus.main }}{{ with .Page }}
- [{{ .Title }}]({{ .Permalink }}index.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}{{ end }}

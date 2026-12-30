{{ with .Title }}# {{ . }}{{ end }}
{{ with .Description }}
> {{ . }}
{{ end }}
[Docs index]({{ "llms.txt" | absURL }})

{{ partial "markdown-content.md" . }}
{{ if .Pages }}## Pages
{{ range .Pages }}
- [{{ .Title }}]({{ .Permalink }}index.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}
{{ end }}

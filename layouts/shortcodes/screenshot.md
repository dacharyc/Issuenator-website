{{- /* Markdown output of the screenshot shortcode: the light image, with the caption below it. */ -}}
![{{ .Get "alt" }}]({{ printf "images/screenshots/%s-light.webp" (.Get "name") | absURL }})
{{- with .Get "caption" }}

*{{ . }}*
{{- end }}

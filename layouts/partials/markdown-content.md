{{- /*
  A page's content for the markdown output: the source markdown with shortcodes rendered by
  their .md templates (layouts/shortcodes/*.md) and relative links made absolute. Markdown gets
  copied away from the site, into an agent's context or another repo, where a relative link no
  longer resolves. Handles the three forms the content uses: /path/, ../sibling/, and child/.
*/ -}}
{{- $content := .RenderShortcodes -}}
{{- $content = replaceRE `\]\(/([^)]*)\)` (printf "](%s$1)" site.BaseURL) $content -}}
{{- with .Parent }}{{ $content = replaceRE `\]\(\.\./([^)]*)\)` (printf "](%s$1)" .Permalink) $content }}{{ end -}}
{{- $content = replaceRE `\]\(([A-Za-z0-9][^):]*)\)` (printf "](%s$1)" .Permalink) $content -}}
{{- $content -}}

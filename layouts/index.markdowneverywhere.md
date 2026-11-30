{{- $posts := (where .Site.RegularPages "Type" "post").ByDate.Reverse -}}
{{- $homePath := .RelPermalink -}}
{{- $titlePattern := "[\\\\`*_\\[\\]<>#~&]" -}}
{{- $siteTitle := default "Recent posts" .Site.Title | replaceRE `[\r\n]+` " " | replaceRE $titlePattern `\$0` -}}
{{- printf "# %s" $siteTitle -}}

{{- range $index, $post := $posts -}}
  {{- /* Explicit post URLs can make alternate page outputs overwrite the HTML file. Publish a separate resource instead. */ -}}
  {{- $postPath := substr $post.RelPermalink (len $homePath) -}}
  {{- with $post.Params.url -}}
    {{- $postPath = replaceRE `^/+` "" . -}}
  {{- end -}}
  {{- $markdownPath := replaceRE `\.[^./]+$` ".md" $postPath -}}
  {{- if eq $markdownPath $postPath -}}
    {{- $markdownPath = printf "%s/index.md" (replaceRE `/$` "" $postPath) -}}
  {{- end -}}

  {{- $title := $post.Title | replaceRE `[\r\n]+` " " | replaceRE $titlePattern `\$0` -}}
  {{- $body := partial "markdown-everywhere/body.html" $post -}}
  {{- $markdown := $body -}}
  {{- with $title -}}
    {{- $markdown = printf "# %s\n\n%s" . $body -}}
  {{- end -}}
  {{- $file := resources.FromString $markdownPath $markdown -}}
  {{- $markdownURL := $file.RelPermalink -}}

  {{- if lt $index 25 -}}
    {{- $label := default ($post.Date.Format "2006-01-02") $title -}}
    {{- printf "\n\n## [%s](<%s>)\n\n%s" $label $markdownURL (replaceRE `[\r\n]+$` "" $body) -}}
  {{- end -}}
{{- end -}}
{{- "\n" -}}

You must have a basic knowledge of CSS and GitHub to contribute themes.

### Create a pull request on this repository and make these changes:

1. Add CSS to style.css in this format: (replace the class name and variable values with the correct one for your theme)
```css
/* Light theme setting */
.light {
	--accent: #009a9a;
	--green: #00a229;
	--text: black;
	--foreground: #f5f5f5;
	--background: #ddd;
	--outside: #ececec;
	--post: #eee;
	--panel-border: 1px solid #ccc;
	--highlighted: white;
	--visited: #555;
	--shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}
```

2. Append the theme name to [`settings.html`](https://github.com/spikecodes/libreddit/blob/master/templates/settings.html) line 18:
```diff
-{% call utils::options(prefs.theme, ["system", "light", "dark", "other_existing_themes"], "system") %}
+{% call utils::options(prefs.theme, ["system", "light", "dark", "other_existing_themes", "your_theme"], "system") %}
```

3. List theme name in the possible values for [the "THEME" environment variable in `README.md`](https://github.com/spikecodes/libreddit/blob/master/README.md#change-default-settings).
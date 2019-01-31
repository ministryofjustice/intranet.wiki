* Troubleshooting: to make sure you can see CSS and JS changes

Compile CSS and JS. `cd` into `~/intranet/wp-content/themes/clarity`. Run `npm install && gulp`. Then copy compiled files to `~/intranet/docker/bedrock_volume/web/app/themes/intranet-theme-clarity`. 

You may want to create your own automated process for copying these files. TODO// fix this legacy copying issue.

For example create a makefile or build a gulp file:
```
move:
	rsync -a --delete ~/intranet/wp-content/themes/mojintranet ~/intranet/docker/bedrock_volume/web/app/themes/
	rsync -a --delete ~/intranet/wp-content/themes/clarity/* ~/intranet/docker/bedrock_volume/web/app/themes/intranet-theme-clarity

pluginmove:
	rsync -rtvu --delete ~/intranet/wp-content/plugins/notify-for-wordpress ~/intranet/docker/bedrock_volume/web/app/plugins/
```
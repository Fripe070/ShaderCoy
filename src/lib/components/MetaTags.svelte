<script lang="ts" module>
	import { asset, resolve } from "$app/paths";

	export const prerender = true;

	const title = "ShaderCoy";
	const description = "A web-based shader editor with a powerful live preview.";
	const canonical = resolve("/");

	const icons = [
		{ src: asset("icon-192.webp"), sizes: "192x192" },
		{ src: asset("icon-512.webp"), sizes: "512x512" },
		{ src: asset("icon-1024.webp"), sizes: "1024x1024" },
	].map((icon) => ({
		...icon,
		type: "image/webp",
	}));
	export const webManifest = {
		short_name: title,
		name: "ShaderCoy Shader Editor",
		description: description,
		icons,
		display: "standalone",
		background_color: "#21252b",
	};
</script>

<link rel="icon" type="image/svg+xml" href={asset("favicon.svg")} />

<title>{title}</title>
<meta name="description" content={description} />
<link rel="canonical" href={canonical} />
<meta name="generator" content="SvelteKit" />
<meta name="keywords" content="shader, webgl, opengl, glsl, editor, graphics programming, 3D, 2D" />
<meta name="author" content="fripe" />

<meta property="og:title" content={title} />
<meta property="og:description" content={description} />
<meta property="og:type" content="website" />
<meta property="og:url" content={canonical} />
<meta property="og:image" content={asset("preview.webp")} />
<meta property="og:image:type" content="image/webp" />
<meta property="og:image:alt" content="ShaderCoy Logo" />

<meta name="twitter:card" content="summary" />
<meta name="twitter:creator" content="@Fripe16" />

<meta name="color-scheme" content="dark light" />
<meta name="theme-color" content="#21252b" media="(prefers-color-scheme: dark)" />
<meta name="theme-color" content="#eaeaeb" media="(prefers-color-scheme: light)" />

<link rel="manifest" href={resolve("/manifest.webmanifest")} />

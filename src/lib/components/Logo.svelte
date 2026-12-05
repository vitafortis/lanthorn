<script lang="ts">
	let { size = 28 }: { size?: number } = $props();
	// Gradient ids must be unique per instance; the logo appears more than once on some pages.
	const id = $props.id();
</script>

<svg width={size} height={size} viewBox="0 0 32 32" aria-hidden="true" class="shrink-0">
	<defs>
		<linearGradient id="{id}-tile" x1="0" y1="0" x2="1" y2="1">
			<stop offset="0" stop-color="#1f1631" />
			<stop offset="1" stop-color="#0d0916" />
		</linearGradient>
		<radialGradient id="{id}-glow" cx="0.5" cy="0.5" r="0.5">
			<stop offset="0" stop-color="#f5f3ff" />
			<stop offset="0.5" stop-color="#c4b5fd" stop-opacity="0.8" />
			<stop offset="1" stop-color="#a78bfa" stop-opacity="0" />
		</radialGradient>
	</defs>
	<rect width="32" height="32" rx="8" fill="url(#{id}-tile)" />
	<rect x="0.5" y="0.5" width="31" height="31" rx="7.5" fill="none" stroke="#a78bfa" stroke-opacity="0.25" />
	<circle cx="16" cy="16" r="10" fill="none" stroke="#a78bfa" stroke-opacity="0.6" stroke-width="1.8" />
	<!-- A horn lantern: a flame behind a translucent pane, hung from a ring. -->
	<g transform="translate(16 16.4) scale(1.16) translate(-16 -16)">
		<circle cx="16" cy="9.9" r="1.35" fill="none" stroke="#fff" stroke-width="1.3" />
		<path d="M12.9 13.2 14.7 11.3h2.6l1.8 1.9Z" fill="#fff" />
		<rect x="12.6" y="13.7" width="6.8" height="6.9" rx="1.4" fill="#fff" fill-opacity="0.1" stroke="#fff" stroke-width="1.3" />
		<ellipse cx="16" cy="17.15" rx="3.1" ry="3.4" fill="url(#{id}-glow)" />
		<ellipse cx="16" cy="17.35" rx="1" ry="1.4" fill="#fff" />
		<rect x="12" y="21" width="8" height="1.7" rx="0.85" fill="#fff" />
	</g>
</svg>

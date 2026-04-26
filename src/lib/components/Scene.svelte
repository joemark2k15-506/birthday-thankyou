<script lang="ts">
	import { T, useTask } from '@threlte/core';
	import { onMount } from 'svelte';

	let rotationX = $state(0);
	let rotationY = $state(0);
	
	let targetRotationX = $state(0);
	let targetRotationY = $state(0);

	// Device orientation for parallax
	onMount(() => {
		const handleOrientation = (event: DeviceOrientationEvent) => {
			if (event.beta && event.gamma) {
				// beta is front-to-back tilt in degrees, where front is positive
				// gamma is left-to-right tilt in degrees, where right is positive
				targetRotationX = (event.beta - 45) * 0.02; 
				targetRotationY = event.gamma * 0.02;
			}
		};

		if (typeof window !== 'undefined' && window.DeviceOrientationEvent) {
			window.addEventListener('deviceorientation', handleOrientation);
		}

		return () => {
			if (typeof window !== 'undefined' && window.DeviceOrientationEvent) {
				window.removeEventListener('deviceorientation', handleOrientation);
			}
		};
	});

	// Animate object
	useTask((delta: number) => {
		// Base gentle rotation
		rotationX += delta * 0.2;
		rotationY += delta * 0.3;
	});
</script>

<T.PerspectiveCamera
	makeDefault
	position={[0, 0, 5]}
	fov={45}
>
	<T.PointLight position={[0, 0, 5]} color="#bc13fe" intensity={2} />
	<T.PointLight position={[5, 5, -5]} color="#00f3ff" intensity={2} />
</T.PerspectiveCamera>

<T.AmbientLight intensity={0.5} />

<T.Mesh rotation={[rotationX + targetRotationX, rotationY + targetRotationY, 0]}>
	<T.IcosahedronGeometry args={[1.5, 0]} />
	<T.MeshStandardMaterial
		color="#bc13fe"
		emissive="#bc13fe"
		emissiveIntensity={0.5}
		wireframe={true}
	/>
</T.Mesh>

<!-- Inner solid core -->
<T.Mesh rotation={[-(rotationX + targetRotationX), -(rotationY + targetRotationY), 0]}>
	<T.IcosahedronGeometry args={[1, 1]} />
	<T.MeshStandardMaterial
		color="#00f3ff"
		emissive="#00f3ff"
		emissiveIntensity={0.2}
		roughness={0.2}
		metalness={0.8}
	/>
</T.Mesh>

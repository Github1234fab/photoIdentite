<script>
  import { onMount } from 'svelte';
  import { seoStore } from '$lib/stores/seoStore.svelte.js';
  import Hero from '$lib/components/Hero.svelte';
  import About from '$lib/components/About.svelte';
  import Services from '$lib/components/Services.svelte';
  import Faq from '$lib/components/Faq.svelte';
  import Access from '$lib/components/Access.svelte';
  import IdidemBanner from '$lib/components/IdidemBanner.svelte';
  import LocalHub from '$lib/components/LocalHub.svelte';

  onMount(() => {
    seoStore.city = null;
    seoStore.intention = null;
  });
</script>

<svelte:head>
  <title>Photographe Photo d'identité Thurins & Monts du Lyonnais — Studio Fabien Marceau</title>
  <meta name="description" content="Photographe professionnel à Thurins (Monts du Lyonnais, 69510) : photos d'identité conformes, e-photo numérique ANTS (permis, titre de séjour, passeport, CNI, visa), spécialiste bébé et enfant." />
  <link rel="canonical" href="https://photo-identite-thurins.fr" />
</svelte:head>

<Hero />
<About />
<Services />
<IdidemBanner />
<LocalHub />
<Faq />
<Access />

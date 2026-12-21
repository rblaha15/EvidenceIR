<script lang="ts">
    import { dev } from '$app/environment';
    import { afterNavigate, beforeNavigate, goto } from '$app/navigation';
    import { page } from '$app/state';
    import { getIsLoggedIn, getSessionData, isLoggedIn, pendingSessionData } from '$lib/client/auth';
    import arrays from '$lib/client/db/arrays';
    import DangerAlert from '$lib/components/alerts/DangerAlert.svelte';
    import Navigation from '$lib/components/nav/Navigation.svelte';
    import TableOfContents from '$lib/components/nav/TableOfContents.svelte';
    import { Button } from '$lib/components/ui/button';
    import { Progress } from '$lib/components/ui/progress';
    import { Separator } from '$lib/components/ui/separator';
    import { Spinner } from '$lib/components/ui/spinner';
    import {
        appUrl,
        backButton,
        endLoading,
        environment,
        hideNav,
        hideTitle,
        initialRouteLoggedIn,
        initialRouteLoggedOut,
        progress,
        startLoading,
        title
    } from '$lib/helpers/globals';
    import { relUrl } from '$lib/helpers/runes.svelte';
    import { preferredLanguage, setUserPreferredLanguage } from '$lib/languages';
    import { ArrowLeft } from '@lucide/svelte';
    import { onMount, type Snippet } from 'svelte';
    import type { EventHandler } from 'svelte/elements';
    import type { LayoutData } from './$types';

    interface Props {
        data: LayoutData;
        children?: Snippet;
    }

    let { children, data }: Props = $props();

    const t = $derived(data.translations);

    onMount(async () => {
        beforeNavigate(() => {
            startLoading();
        });
        afterNavigate(() => {
            endLoading();
        });
    });

    const processGoto = async (url: URL) => {
        const link = url.searchParams.get('goto');
        if (!link) return;
        url.searchParams.delete('goto');
        await goto(url, { replaceState: true });
        await goto(link);
    };

    $effect(() => {
        processGoto(page.url);
    });

    const currentLangLength = $derived(data.isLanguageFromUrl ? (data.languageCode?.length ?? -1) : -1);
    const path = $derived(page.url.pathname.slice(currentLangLength + 1) || '/');

    const fixUrl = async () => {
        if (path == '/') {
            const isLoggedIn = await getIsLoggedIn();
            const route = isLoggedIn ? initialRouteLoggedIn : initialRouteLoggedOut;
            const lang = data.isLanguageFromUrl ? data.languageCode : '?';
            return await goto(relUrl(route, lang));
        }
        if (!data.isLanguageFromUrl)
            return await goto('/' + await preferredLanguage() + path + page.url.search + page.url.hash, {
                replaceState: true,
                invalidateAll: true
            });
        document.documentElement.lang = data.languageCode;
        // Wait for auth to load in, so we set the language data to the correct store for the correct user
        await getSessionData();
        setUserPreferredLanguage(data.languageCode);
    };
    $effect(() => {
        page.url;
        fixUrl();
    });

    type E = { name: string; message: string; fileName: any; lineNumber: any; columnNumber: any };
    let error = $state<E>();

    const handleError: EventHandler<PromiseRejectionEvent, Window> = e => {
        const r = e.reason as Error;
        if (r.message.startsWith('ServiceWorker')) return;
        error = {
            name: r.name,
            message: r.message,
            fileName: 'fileName' in r ? r.fileName || '' : '',
            lineNumber: 'lineNumber' in r ? r.lineNumber || '' : '',
            columnNumber: 'columnNumber' in r ? r.columnNumber || '' : '',
        };
    };

    const showTOC = $derived(page.route.id?.includes('[form=form]') && !page.error);
    let hideWarning = $state(false);

    onMount(arrays.trySyncArrays)

    onMount(() => {
        document.documentElement.lang = data.languageCode;
    });
</script>

<svelte:window onunhandledrejection={handleError} />

<svelte:head>
    <title>{dev ? '(dev) ' : ''}SEIR :: {$title}</title>
    <meta name="description" content="Seznam a evidence regulátorů">

    {#if page.route.id === '/[[lang]]/(requiresLogin)/detail'}
        <meta property="og:title" content="Regulus SEIR">
        <meta property="og:description" content="Seznam a evidence regulátorů">
        <meta property="og:image" content={appUrl + '/api/card' + page.url.search}>
        <meta property="og:url" content={page.url.href}>
        <meta property="og:type" content="website">

        <meta name="twitter:card" content="summary_large_image">
        <meta name="twitter:title" content="Regulus SEIR">
        <meta name="twitter:description" content="Seznam a evidence regulátorů">
        <meta name="twitter:image" content={appUrl + '/api/card' + page.url.search}>
    {/if}
</svelte:head>

{#snippet loading()}
    <Spinner class="m-4 size-8 text-danger" />
{/snippet}

{#snippet errorAlert(error: E)}
    <DangerAlert class="m-4" title={error.name}>
        {#each error.message.split('\n') as line}
            <span class="block">{line}</span>
        {/each}
        {#if error.fileName || error.lineNumber || error.columnNumber}
            <Separator />
            <p class="text-end">{error.fileName}:{error.lineNumber}:{error.columnNumber}</p>
        {/if}
    </DangerAlert>
{/snippet}

{#snippet content()}
    <Navigation {t} />
    <div class={['flex h-full flex-col', $isLoggedIn && !$hideNav ? 'pt-13 md:pt-24 min-[69rem]:pt-13' : 'pt-13']}>
        {#if environment != 'production' && !hideWarning}
            <DangerAlert title="SEIR2 – Testovací verze" class="rounded-none"
                         description="Provedené změny v této aplikaci se nepropíšou do produkční aplikace a mohou být kdykoliv přepsány!"
                         action={{ text: 'Skrýt', onclick: () => hideWarning = true }} />
        {/if}
        <div class="grow overflow-y-auto scrollbar-gutter-stable">
            <Progress
                class="rounded-none bg-transparent absolute transition-transform duration-500 origin-top {$progress === 'load' ? 'scale-y-100' : 'scale-y-0'}"
                value={$progress === 'load' ? 90 : $progress === 'done' ? 100 : 0}
                aria-label="Page loading…"
            />
            <main class="flex min-h-full w-full justify-center gap-16 px-4 pb-2 md:px-8">
                <div class="flex w-full flex-col gap-4 pt-10 max-w-7xl has-[+.toc]:max-w-2xl has-[#admin-tabs]:max-w-full">
                    {#if !$hideTitle}
                        <h1 id="main-title" class="flex items-center gap-4">
                            {#if $backButton}
                                <Button size="icon" variant="ghost" onclick={() => history.back()}>
                                    <ArrowLeft class="size-8" />
                                    <span class="sr-only">{t.nav.back}</span>
                                </Button>
                            {/if}
                            {$title}
                        </h1>
                    {/if}
                    {@render children?.()}
                </div>
                {#if showTOC}
                    {#key page.url.pathname + page.url.search}
                        <div class="toc sticky top-0 hidden h-full w-96 pt-4 md:block">
                            <TableOfContents {t} />
                        </div>
                    {/key}
                {/if}
            </main>
        </div>
    </div>
{/snippet}

{#if !data.isLanguageFromUrl || path === '/'}
    {@render loading()}
{:else}
    {#if $pendingSessionData == 'pending'}
        {#if !error}
            {@render loading()}
        {:else}
            {@render errorAlert(error)}
        {/if}
    {:else}
        {@render content()}
    {/if}
{/if}

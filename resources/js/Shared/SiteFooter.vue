<script setup>
import { computed } from 'vue'
import { Link, usePage } from '@inertiajs/vue3'
import { Mail, Share2 } from 'lucide-vue-next'
import { simpleIconSvgUrl } from '../utils/simpleIconCdn.js'

const page = usePage()
const year = computed(() => new Date().getFullYear())
const footer = computed(() => page.props.footer ?? {})
const contactEmail = 'Creafynest@gmail.com'
const socialIconSlugs = {
  facebook: 'facebook',
  github: 'github',
  instagram: 'instagram',
  linkedin: 'linkedin',
  pinterest: 'pinterest',
  reddit: 'reddit',
  snapchat: 'snapchat',
  tiktok: 'tiktok',
  threads: 'threads',
  twitter: 'x',
  wechat: 'wechat',
  whatsapp: 'whatsapp',
  x: 'x',
  youtube: 'youtube',
}

const socialLinks = computed(() =>
  (footer.value.socials ?? [])
    .filter((social) => social?.label && social?.href)
    .map((social) => {
      const key = String(social.label).trim().toLowerCase().replace(/^@/, '')

      return {
        ...social,
        iconUrl: socialIconSlugs[key] ? simpleIconSvgUrl(socialIconSlugs[key]) : '',
      }
    }),
)

const serviceColumns = computed(() => {
  const columns = footer.value.columns ?? []

  return columns.filter((column) => {
    const key = String(column?.key || '').toLowerCase()
    return Array.isArray(column?.links) && column.links.length > 0 && !['consultancy', 'solutions'].includes(key)
  })
})
</script>

<template>
  <footer class="bg-[#141416] text-slate-400" role="contentinfo" aria-label="Site footer">
    <div class="mx-auto max-w-7xl px-4 py-10 sm:px-6 lg:px-8">
      <div class="flex flex-col gap-8 lg:flex-row lg:items-start lg:justify-between">
        <div class="flex items-center gap-4">
          <Link
            href="/"
            class="group inline-flex items-center focus:outline-none focus-visible:ring-2 focus-visible:ring-white/40 focus-visible:ring-offset-2 focus-visible:ring-offset-[#141416]"
            :aria-label="footer.home_aria_label || 'Home'"
          >
            <img
              :src="footer.logo_url || '/images/creafynest-logo.png'"
              :alt="footer.logo_alt || 'Site logo'"
              class="h-10 w-auto"
              width="220"
              height="86"
              fetchpriority="low"
            >
          </Link>
        </div>

        <nav v-if="serviceColumns.length" aria-label="Service categories" class="flex-1">
          <div class="grid gap-6 sm:grid-cols-2 xl:grid-cols-3">
            <div v-for="column in serviceColumns" :key="column.key || column.heading" class="space-y-3">
              <p class="text-xs font-semibold uppercase tracking-[0.18em] text-slate-500">
                {{ column.heading }}
              </p>
              <ul class="space-y-2 text-sm">
                <li v-for="item in column.links" :key="item.label">
                  <Link :href="item.href" class="text-slate-300 transition hover:text-white">
                    {{ item.label }}
                  </Link>
                </li>
              </ul>
            </div>
          </div>
        </nav>

        <div class="shrink-0 lg:pt-1">
          <p class="mb-2 text-xs font-semibold uppercase tracking-[0.18em] text-slate-500">Contact</p>
          <a
            :href="'mailto:' + contactEmail"
            class="inline-flex items-center gap-2 text-sm text-slate-300 transition hover:text-white"
          >
            <Mail class="h-4 w-4" stroke-width="1.6" aria-hidden="true" />
            {{ contactEmail }}
          </a>
          <div v-if="socialLinks.length" class="mt-5">
            <p class="mb-2 text-xs font-semibold uppercase tracking-[0.18em] text-slate-500">
              {{ footer.connect_heading || 'Connect with us' }}
            </p>
            <ul class="flex flex-wrap gap-2">
              <li v-for="social in socialLinks" :key="social.label + social.href">
                <a
                  :href="social.href"
                  :aria-label="social.label"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex h-9 w-9 items-center justify-center rounded-full bg-white/10 text-slate-300 transition hover:bg-white/20 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/60"
                >
                  <img
                    v-if="social.iconUrl"
                    :src="social.iconUrl"
                    alt=""
                    aria-hidden="true"
                    class="h-4 w-4 brightness-0 invert"
                    loading="lazy"
                  >
                  <Share2 v-else class="h-4 w-4" aria-hidden="true" />
                </a>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <div class="mt-8 border-t border-white/10 pt-5 text-center text-xs text-slate-500 sm:text-left">
        © {{ year }} {{ footer.copyright_entity || 'Creafynest' }}. All rights reserved.
      </div>
    </div>
  </footer>
</template>

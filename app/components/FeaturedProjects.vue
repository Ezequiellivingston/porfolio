<script setup lang="ts">
import type { FeaturedProject } from '~/data/portfolio'

defineProps<{
  projects: FeaturedProject[]
}>()
</script>

<template>
  <div class="featured-projects">
    <article
      v-for="(project, index) in projects"
      :key="project.title"
      v-reveal="{ delay: index * 60 }"
      class="featured"
      :style="{ '--project-accent': project.accent }"
    >
      <div class="featured__media">
        <img
          :src="project.image"
          :alt="project.imageAlt"
          width="1280"
          height="860"
          loading="lazy"
          decoding="async"
        >
        <span class="featured__category">
          <span
            class="featured__dot"
            aria-hidden="true"
          />
          {{ project.category }}
        </span>
      </div>

      <div class="featured__body">
        <div class="featured__head">
          <h4 class="featured__title">
            {{ project.title }}
          </h4>
          <span class="featured__year mono">{{ project.year }}</span>
        </div>

        <p class="featured__tagline">
          {{ project.tagline }}
        </p>
        <p class="featured__description">
          {{ project.description }}
        </p>

        <div class="featured__block">
          <p class="featured__label">
            Funcionalidades y decisiones técnicas
          </p>
          <ul class="featured__highlights">
            <li
              v-for="highlight in project.highlights"
              :key="highlight"
            >
              {{ highlight }}
            </li>
          </ul>
        </div>

        <ul
          class="featured__stack"
          aria-label="Stack tecnológico"
        >
          <li
            v-for="tech in project.stack"
            :key="tech"
            class="featured__tech mono"
          >
            {{ tech }}
          </li>
        </ul>

        <div class="featured__footer">
          <p class="featured__role mono">
            {{ project.role }}
          </p>
          <a
            :href="project.url"
            target="_blank"
            rel="noopener noreferrer"
            class="featured__cta"
            :aria-label="`Visitar ${project.title} (se abre en una pestaña nueva)`"
          >
            Visitar proyecto
            <AppIcon
              name="external"
              :size="16"
            />
          </a>
        </div>
      </div>
    </article>
  </div>
</template>

<style scoped>
.featured-projects {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
}

.featured {
  display: flex;
  flex-direction: column;
  border: 1px solid var(--border);
  border-radius: var(--radius);
  background: var(--bg-elevated);
  box-shadow: var(--shadow-sm);
  overflow: hidden;
  transition: box-shadow 0.2s ease;
}

.featured:hover {
  box-shadow: var(--shadow-md);
}

.featured__media {
  position: relative;
  aspect-ratio: 16 / 10;
  background: var(--bg-soft);
  border-bottom: 3px solid var(--project-accent);
}

.featured__media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.featured__category {
  position: absolute;
  top: 12px;
  left: 12px;
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border: 1px solid var(--border);
  border-radius: 999px;
  background: color-mix(in srgb, var(--bg-elevated) 88%, transparent);
  box-shadow: var(--shadow-sm);
  color: var(--text);
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  backdrop-filter: blur(6px);
}

.featured__dot {
  width: 8px;
  height: 8px;
  flex-shrink: 0;
  border-radius: 50%;
  background: var(--project-accent);
}

.featured__body {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 12px;
  padding: 20px 22px 22px;
}

.featured__head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
}

.featured__title {
  margin: 0;
  font-size: 1.15rem;
}

.featured__year {
  flex-shrink: 0;
  color: var(--text-muted);
  font-size: 0.76rem;
}

.featured__tagline {
  margin: 0;
  color: var(--text);
  font-size: 0.98rem;
  font-weight: 600;
}

.featured__description {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.92rem;
  line-height: 1.6;
}

.featured__label {
  margin: 0 0 8px;
  color: var(--text-muted);
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  text-transform: uppercase;
}

.featured__highlights {
  margin: 0;
  padding-left: 18px;
  color: var(--text-muted);
  font-size: 0.9rem;
}

.featured__highlights li {
  margin-bottom: 6px;
}

.featured__highlights li:last-child {
  margin-bottom: 0;
}

.featured__highlights li::marker {
  color: var(--project-accent);
}

.featured__stack {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  list-style: none;
  margin: 0;
  padding: 0;
}

.featured__tech {
  padding: 3px 9px;
  border: 1px solid color-mix(in srgb, var(--project-accent) 24%, var(--border));
  border-radius: 999px;
  background: color-mix(in srgb, var(--project-accent) 9%, transparent);
  color: var(--text);
  font-size: 0.76rem;
  font-weight: 600;
}

.featured__footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-top: auto;
  padding-top: 14px;
  border-top: 1px solid var(--border);
}

.featured__role {
  margin: 0;
  color: var(--text-muted);
  font-size: 0.78rem;
}

.featured__cta {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  color: var(--accent);
  font-size: 0.86rem;
  font-weight: 700;
}

.featured__cta:hover {
  color: var(--accent-strong);
}

@media (max-width: 860px) {
  .featured-projects {
    grid-template-columns: 1fr;
  }
}
</style>

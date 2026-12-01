
<script setup>
import { ref } from 'vue'

const animalName = ref('')
const animals = ref([])
const loading = ref(false)
const error = ref('')

const apiKey = 'kQPUzeFukh88oh5UYAxY1SXTnGh8XacWN4UJBHWy'

async function getAnimals() {
    if (!animalName.value.trim()) {
        error.value = 'Vul een diernaam in'
        return
    }

    loading.value = true
    error.value = ''
    animals.value = []

    try {
        const response = await fetch(
            `https://api.api-ninjas.com/v1/animals?name=${encodeURIComponent(animalName.value)}`,
            {
                method: 'GET',
                headers: {
                    'X-Api-Key': apiKey
                }
            }
        )

        if (!response.ok) {
            throw new Error('Er is iets misgegaan met de API')
        }

        const data = await response.json()

        animals.value = data

        if (data.length === 0) {
            error.value = 'Geen dieren gevonden'
        }

    } catch (err) {
        error.value = err.message
    } finally {
        loading.value = false
    }
}
</script>

<template>
    <section class="animals-section">
        <div class="animals-container">
            <header class="animals-header">
                <p class="eyebrow">Ontdek de natuur</p>
                <h1>Dieren zoeken</h1>
                <p class="intro">Ontdek meer over de dieren die onze tuin bezoeken.</p>
            </header>

            <div class="search-form">
                <input
                    v-model="animalName"
                    type="text"
                    placeholder="Zoek een dier, bijvoorbeeld fox"
                    aria-label="Naam van het dier"
                    @keyup.enter="getAnimals"
                >

                <button :disabled="loading" @click="getAnimals">
                    {{ loading ? 'Zoeken...' : 'Zoeken' }}
                </button>
            </div>

            <p v-if="loading" class="status-message">Dieren ophalen...</p>

            <p v-if="error" class="status-message error-message">{{ error }}</p>

            <div v-if="animals.length" class="animal-list">
                <article v-for="animal in animals" :key="animal.name" class="animal-card">
                    <h2>{{ animal.name }}</h2>

                    <dl>
                        <div>
                            <dt>Wetenschappelijke naam</dt>
                            <dd>{{ animal.taxonomy.scientific_name }}</dd>
                        </div>
                        <div>
                            <dt>Leefgebied</dt>
                            <dd>{{ animal.characteristics.habitat }}</dd>
                        </div>
                        <div>
                            <dt>Voeding</dt>
                            <dd>{{ animal.characteristics.diet }}</dd>
                        </div>
                        <div>
                            <dt>Levensduur</dt>
                            <dd>{{ animal.characteristics.lifespan }}</dd>
                        </div>
                    </dl>
                </article>
            </div>
        </div>
    </section>
</template>

<style scoped>
.animals-section {
    padding: 48px 24px;
}

.animals-container {
    width: min(100%, 900px);
    margin: 0 auto;
    padding: 40px;
    color: #26332c;
    background: #fff;
    border-radius: 20px;
    box-shadow: 0 16px 40px rgb(0 0 0 / 16%);
}

.animals-header {
    margin-bottom: 28px;
    text-align: center;
}

.eyebrow {
    margin: 0 0 8px;
    color: #54845e;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.12em;
    text-transform: uppercase;
}

.animals-header h1 {
    margin: 0;
    font-size: clamp(1.8rem, 4vw, 2.4rem);
}

.intro {
    margin: 10px 0 0;
    color: #68736c;
}

.search-form {
    display: flex;
    gap: 12px;
}

.search-form input {
    flex: 1;
    min-width: 0;
    padding: 13px 16px;
    color: #26332c;
    background: #f7f9f7;
    border: 1px solid #dce4dd;
    border-radius: 10px;
    font: inherit;
}

.search-form input:focus {
    border-color: #54845e;
    outline: 3px solid rgb(84 132 94 / 18%);
}

.search-form button {
    padding: 13px 22px;
    color: #fff;
    background: #477a52;
    border: 0;
    border-radius: 10px;
    font: inherit;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 160ms ease;
}

.search-form button:hover:not(:disabled) {
    background: #376441;
}

.search-form button:disabled {
    cursor: wait;
    opacity: 0.7;
}

.status-message {
    margin: 20px 0 0;
    color: #68736c;
    text-align: center;
}

.error-message {
    color: #b42318;
}

.animal-list {
    display: grid;
    gap: 16px;
    margin-top: 28px;
}

.animal-card {
    padding: 22px;
    background: #f7f9f7;
    border: 1px solid #e6ece7;
    border-radius: 14px;
}

.animal-card h2 {
    margin: 0 0 18px;
    color: #376441;
    text-transform: capitalize;
}

.animal-card dl {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 16px;
    margin: 0;
}

.animal-card dt {
    margin-bottom: 4px;
    color: #68736c;
    font-size: 0.85rem;
}

.animal-card dd {
    margin: 0;
    overflow-wrap: anywhere;
}

@media (max-width: 600px) {
    .animals-section {
        padding: 28px 16px;
    }

    .animals-container {
        padding: 28px 20px;
    }

    .search-form {
        flex-direction: column;
    }

    .animal-card dl {
        grid-template-columns: 1fr;
    }
}
</style>

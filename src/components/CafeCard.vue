<script setup>
import { computed } from 'vue'
import CafeImage from '@/components/CafeImage.vue'

const props = defineProps({
  description: {
    type: String,
    default: 'No review yet',
  },
  docId: {
    type: String,
    required: true,
  },
  favorite: {
    type: Boolean,
    default: false,
  },
  location: {
    type: String,
    default: 'United States',
  },
  name: {
    type: String,
    required: true,
  },
  price: {
    type: Number,
    default: 1,
  },
  rating: {
    type: Number,
    default: 0,
  },
})

const priceSymbol = computed(() => {
  switch (props.price) {
    case 1:
      return '$ - Less than $10'
    case 2:
      return '$$ - Between $10 to $30'
    case 3:
      return '$$$ - Between $30 to $60'
    case 4:
      return '$$$$ - More than $60'
    default:
      return 'No price defined'
  }
})
</script>

<template>
  <v-card dark class="mb-4">
    <v-row>
      <v-col cols="3">
        <v-container>
          <CafeImage />
        </v-container>
      </v-col>
      <v-col>
        <v-card-item>
          <v-card-title>
            {{ name }}
          </v-card-title>

          <v-card-subtitle v-if="favorite">
            <v-icon
              color="error"
              icon="mdi-fire-circle"
              size="small"
              class="mr-1"
            />
            <span class="mr-1">Favorite</span>
          </v-card-subtitle>
        </v-card-item>

        <v-card-text>
          <v-row align="center" class="mx-0">
            <v-rating
              :model-value="rating"
              color="amber"
              density="compact"
              half-increments
              readonly
              size="small"
            />
            <div class="text-grey ms-2">{{ rating }}</div>
          </v-row>

          <div class="my-4 text-subtitle-1">
            {{ priceSymbol }}
          </div>

          <p>{{ description }}</p>
        </v-card-text>
        <v-card-actions>
          <v-btn color="primary" disabled>
            <v-icon icon="mdi-pencil" class="mr-1" /> Edit
          </v-btn>
          <v-btn color="error" text disabled>
            <v-icon icon="mdi-trash-can-outline" class="mr-1" />
            Delete
          </v-btn>
        </v-card-actions>
      </v-col>
    </v-row>
  </v-card>
</template>

<style></style>

<template>
  <div id="product">
    <!-- Add your code here -->
    <p class="text-center d-none">{{ product.product_title }}</p>


    <!-- left side-->
    <div class="container-xxl px-3">
      <div class="row justify-content-center">
        <div class="col-md-12 col-lg-7 col-xl-8 col-xxl-">
          <div class="row g-4 mb-4">
            <div
              v-for="(img, i) in product.media_gallery.slice(0, 4)"
              :key="i"
              class="col-sm-12 col-md-6"
            >
              <img
                :src="img.image"
                :alt="img.alt || product.product_title"
                class="img-fluid gallery-img shadow-sm"
              />
            </div>
          </div>
        </div>

        <!--right side info-->
        <aside class="col-md-12 col-lg-5 col-xl-4 col-xxl">
          <!-- discount label-->
          <div v-if="product.product_offer_label" class="offer-text small mb-2">
            {{ product.product_offer_label }}
          </div>

          <h1 class="h6 fw-semibold mb-2">
            {{ product.product_title }} | {{ product.product_colour }}
          </h1>

          <!--price-->
          <div class="p-3 mb-3 d-flex align-items-center justify-content-between price-box">
            <div class="d-flex gap-4">
              <div>
                <div class="text-muted small">Original</div>
                <div class="text-decoration-line-through">£{{ product.rrp }}</div>
              </div>
              <div>
                <div class="text-muted small">Now</div>
                <div class="fw text-danger">£{{ product.selling_price }}</div>
              </div>
            </div>
            <span v-if="savingPercent > 0" class="text-danger fw-semibold save-text">
              | Save {{ savingPercent }}%
            </span>
          </div>

          <!-- alt colours -->
          <section
            class="mb-3"
            v-if="product.alternative_colours && product.alternative_colours.length"
          >
            <div class="d-flex gap-2">
              <a
                v-for="(alt, i) in product.alternative_colours"
                :key="'alt-' + i"
                :href="alt.url"
                :title="alt.alt_text"
                class="alt-swatch border"
              >
                <img
                  :src="alt.image"
                  :alt="alt.alt_text"
                  width="48" height="48"
                  class="img-fluid"
                  style="object-fit:cover"
                />
              </a>
            </div>
          </section>

          <!--Sizes-->
          <div class="mb-3">
            <label class="text-muted small mb-2">Select Size</label>
            <div class="d-flex flex-wrap gap-2">
              <button
                v-for="size in product.product_size_labels"
                :key="size"
                type="button"
                class="btn size-button"
                :class="selectedSize === size ? 'btn-dark active' : 'btn-outline-secondary'"
                :aria-pressed="selectedSize === size"
                @click="selectedSize = size"
              >
                {{ size }}
              </button>
            </div>
            <button
              type="button"
              class="btn btn-dark w-100 rounded-pill mt-3 add-to-bag"
              :disabled="!selectedSize"
              @click="addToBag"
            >
              Add To Bag
            </button>
          </div>

          <section>
            <h3 class="h6">Description</h3>
            <p class="small">{{ product.product_description }}</p>
            <div class="small" v-html="product.product_bulletpoints"></div>
            <p class="small mb-0">
              <span class="text-muted">Product Code: </span>
              <span class="text-muted">{{ product.product_sku }}</span>
            </p>
          </section>
        </aside>
      </div>
    </div>
  </div>
</template>

<script>
import product from './data/product.json'

export default {
  name: 'ProductPage',
  data() {
    return {
      product,
      selectedSize: null,
      // Add any other data properties you need
    }
  },
  computed: {
    savingPercent() {
      const rrp = Number(this.product.rrp)
      const now = Number(this.product.selling_price)
      if (!rrp || !now || now >= rrp) return 0
      return Math.round(((rrp - now) / rrp) * 100)
    }
  },
  methods: {
    addToBag() {
      if (this.selectedSize) {
        alert(`You have selected size: ${this.selectedSize}`)
      }
    }
  }
}
</script>

<style scoped lang="scss">
/* Styling to be added here if needed. SASS is allowed if preferred */

#product .container {
  max-width: 1240px;
}

#product .container-xxl {
  max-width: 1400px;     
  padding-top: 12px;
  padding-bottom: 24px;
}

.offer-text {
  border-left: 4px solid #c33;
  padding-left: 8px;
}

.price-box { 
  gap: 14px; 
  border-top: 1px solid #ddd;
  border-bottom: 1px solid #ddd;
}
.save-text { white-space: nowrap; }

.alt-swatch img {
  box-shadow: 0 1px 2px rgba(0,0,0,.06);
}

.size-button {
  min-width: 56px;
  min-height: 40px;
  border-radius: 0;
}

.add-to-bag {
  height: 48px;
  font-weight: 600;
}

@media (min-width: 1600px) {
  #product .container-xxl { max-width: 1520px; }
}

</style>
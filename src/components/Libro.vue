<template>
  <div class="libro-card">
    <div class="imagen-container" 
         @mouseover="hover = true" 
         @mouseleave="hover = false"
         @mousemove="moveZoom">
      <img 
        :src="libro.imagen" 
        :alt="libro.nombre" 
        class="libro-imagen" 
        :class="{'zoom': hover}"
        ref="bookImage"
      >
      <div class="zoom-preview" v-if="hover"></div>
    </div>
    <div class="libro-info">
      <h3>{{ libro.nombre }}</h3>
      <p><strong>Autor:</strong> {{ libro.autor }}</p>
      <p><strong>Editorial:</strong> {{ libro.editorial }}</p>
      <p class="descripcion">{{ libro.descripcion }}</p>
      <p class="precio">${{ libro.precio.toLocaleString('es-AR') }}</p>
      <button @click="agregarAlCarrito" class="btn-agregar">
        Agregar al carrito
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    libro: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      hover: false
    }
  },
  methods: {
    agregarAlCarrito() {
      this.$emit('agregar-al-carrito', this.libro);
    },
    moveZoom(e) {
      if (!this.hover) return;
      
      const img = this.$refs.bookImage;
      const container = e.currentTarget;
      const zoomPreview = container.querySelector('.zoom-preview');
      
      const x = e.clientX - container.getBoundingClientRect().left;
      const y = e.clientY - container.getBoundingClientRect().top;
      
      const xPercent = (x / container.offsetWidth) * 100;
      const yPercent = (y / container.offsetHeight) * 100;
      
      img.style.transformOrigin = `${xPercent}% ${yPercent}%`;
      
      if (zoomPreview) {
        zoomPreview.style.backgroundImage = `url(${this.libro.imagen})`;
        zoomPreview.style.backgroundPosition = `${xPercent}% ${yPercent}%`;
        zoomPreview.style.backgroundSize = `${img.naturalWidth}px ${img.naturalHeight}px`;
      }
    }
  }
}
</script>

<style scoped>
.libro-card {
  border: 1px solid #e1e1e1;
  border-radius: 8px;
  overflow: hidden;
  width: 280px;
  margin: 15px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.3s ease;
  position: relative;
}

.libro-card:hover {
  transform: translateY(-5px);
}

.imagen-container {
  height: 350px;
  overflow: hidden;
  position: relative;
  cursor: zoom-in;
}

.libro-imagen {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.libro-imagen.zoom {
  transform: scale(1.8);
}

.zoom-preview {
  position: absolute;
  top: 0;
  left: 100%;
  width: 100%;
  height: 100%;
  background-repeat: no-repeat;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-left: 15px;
  z-index: 100;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
  display: none;
}

.imagen-container:hover .zoom-preview {
  display: block;
}

.libro-info {
  padding: 15px;
}

h3 {
  margin: 0 0 10px 0;
  font-size: 1.2rem;
  color: #333;
}

.descripcion {
  font-size: 0.9rem;
  color: #666;
  margin: 10px 0;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.precio {
  font-weight: bold;
  font-size: 1.3rem;
  color: #2c3e50;
  margin: 15px 0;
}

.btn-agregar {
  background-color: #42b983;
  color: white;
  border: none;
  padding: 10px 15px;
  width: 100%;
  border-radius: 4px;
  cursor: pointer;
  font-size: 1rem;
  transition: background-color 0.3s;
}

.btn-agregar:hover {
  background-color: #369f6e;
}

@media (max-width: 768px) {
  .zoom-preview {
    display: none !important;
  }
  
  .libro-imagen.zoom {
    transform: scale(1.2);
  }
}
</style>
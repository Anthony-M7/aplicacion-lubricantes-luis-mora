<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-img src="../assets/Logo sin Fondo.png" class="header-logo"></ion-img>
        </ion-buttons>
        <ion-title>Lubricantes Luis Mora</ion-title>
      </ion-toolbar>
      <ion-toolbar>
        <ion-searchbar
          :debounce="500"
          v-model="searchText"
          placeholder="Buscar artículos por nombre o marca"
          @ionSearch="handleSearch"
        ></ion-searchbar>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true" class="ion-padding">
      <div v-if="articulos.length > 0">
        <ion-list-header>
          <ion-label>Mostrando {{ articulos.length }} de {{ totalArticulos }} artículos</ion-label>
        </ion-list-header>
        <ion-list>
          <ion-item v-for="articulo in articulos" :key="articulo.id">
            <ion-thumbnail slot="start" class="articulo-thumbnail">
              <ion-img :src="articulo.imagen"></ion-img>
            </ion-thumbnail>
            <ion-label>
              <h2>{{ articulo.nombre }}</h2>
              <p>Marca: {{ articulo.marca }}</p>
              <p>Precio: COP {{ articulo.precio_venta }}</p>
              <p>Cantidad en stock: {{ articulo.stock_actual }}</p>
            </ion-label>
          </ion-item>
        </ion-list>
      </div>
      <div v-else class="ion-text-center">
        <p>No se encontraron artículos.</p>
      </div>
      
      <ion-toolbar v-if="numPages > 1" class="ion-padding-vertical">
        <ion-buttons slot="start">
          <ion-button :disabled="currentPage === 1" @click="changePage(currentPage - 1)">
            Anterior
          </ion-button>
        </ion-buttons>
        <ion-title>Página {{ currentPage }} de {{ numPages }}</ion-title>
        <ion-buttons slot="end">
          <ion-button :disabled="currentPage === numPages" @click="changePage(currentPage + 1)">
            Siguiente
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-content>
  </ion-page>
</template>

<script>
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
  IonThumbnail,
  IonImg,
  IonSearchbar,
  IonListHeader,
  IonButtons,
  IonButton,
  useLoadingController
} from '@ionic/vue';
import { defineComponent, ref, onMounted } from 'vue';
import axios from 'axios';

export default defineComponent({
  name: 'HomePage',
  components: {
    IonPage,
    IonHeader,
    IonToolbar,
    IonTitle,
    IonContent,
    IonList,
    IonItem,
    IonLabel,
    IonThumbnail,
    IonImg,
    IonSearchbar,
    IonListHeader,
    IonButtons,
    IonButton
  },
  setup() {
    const loadingController = useLoadingController();

    const articulos = ref([]);
    const searchText = ref('');
    
    const currentPage = ref(1);
    const totalArticulos = ref(0);
    const numPages = ref(1);
    
    // Esta variable ahora solo se usa en el template para el mensaje "Cargando..."
    // aunque con el loader de Ionic, ya no es tan necesaria.
    const cargando = ref(true); 

    let loader = null;

    const presentLoader = async () => {
        loader = await loadingController.create({
            message: 'Cargando datos...',
            translucent: true,
            backdropDismiss: false,
        });
        await loader.present();
    };

    const dismissLoader = async () => {
        if (loader) {
            await loader.dismiss();
            loader = null; // Reiniciamos el loader para futuras peticiones
        }
    };

    const cargarArticulos = async (page = 1) => {
      cargando.value = true;
      await presentLoader();
      try {
        let url = `http://127.0.0.1:8000/api/articulos/?page=${page}`;
        
        if (searchText.value) {
            url += `&search=${searchText.value}`;
        }

        const response = await axios.get(url);
        
        articulos.value = response.data.results;
        totalArticulos.value = response.data.total_items;
        numPages.value = response.data.num_pages;
        currentPage.value = page;

        console.log('Artículos cargados:', articulos.value);
      } catch (error) {
        console.error('Error al obtener los artículos:', error);
      } finally {
        await dismissLoader();
        cargando.value = false;
      }
    };
    
    const handleSearch = () => {
      currentPage.value = 1;
      cargarArticulos(currentPage.value);
    };

    const changePage = (page) => {
      if (page >= 1 && page <= numPages.value) {
        cargarArticulos(page);
      }
    };

    onMounted(() => {
      cargarArticulos();
    });

    return {
      articulos,
      cargando,
      searchText,
      totalArticulos,
      numPages,
      currentPage,
      handleSearch,
      changePage,
    };
  },
});
</script>

<style scoped>
.header-logo {
  height: 50px;
  margin: 0 10px;
}

.articulo-thumbnail {
  --size: 100px;
}
</style>
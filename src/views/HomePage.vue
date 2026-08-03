<template>
  <ion-page>
    <ion-header :translucent="true">
      <ion-toolbar>
         <ion-icon size="large" slot="start" :icon="personCircle"></ion-icon> 
         <h4>Bem vindo(a), {{ nome }}</h4>
        <ion-title slot="end"> 3BANK</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Blank</ion-title>
        </ion-toolbar>
      </ion-header>

      <div id="container">
    
      </div>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonContent, IonIcon, IonHeader, IonPage, IonTitle, IonToolbar } from '@ionic/vue';
import { personCircle } from 'ionicons/icons';



const nome = '';
</script>

<style scoped>


ion-toolbar {
 --background: rgb(248, 239, 243);
}

h4 {
  font-size: 16px;
  margin-left: 10px;
  color:rgb(107, 104, 104);
}

ion-icon {
  color: var(--ion-color-primary-shade);
   --ionicon-stroke-width: 50px;
  margin-left: 20px;
}

ion-title {
   font-weight: bold;
   color: var(--ion-color-primary-shade);
   }

#container {
  text-align: center;
  position: absolute;
  left: 0;
  right: 0;
  top: 50%;
  transform: translateY(-50%);
}

#container strong {
  font-size: 20px;
  line-height: 26px;
}

#container p {
  font-size: 16px;
  line-height: 22px;
  
  color: #8c8c8c;
  
  margin: 0;
}

#container a {
  text-decoration: none;
}
</style>

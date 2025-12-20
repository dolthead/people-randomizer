<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="success">
        <ion-title>Gift Randomizer</ion-title>
        <ion-buttons slot="end">
          <ion-button icon-only color="light" @click="shufflePeople()">
            <ion-icon slot="icon-only" :icon="shuffleSharp"></ion-icon>
          </ion-button>
          <ion-button icon-only color="light" @click="deleteAll()">
            <ion-icon slot="icon-only" :icon="trashSharp"></ion-icon>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">

      <div class="row">
        <div class="column">
          <ion-list>
            <ion-list-header>Grandkids</ion-list-header>

            <ion-item-sliding v-for="(person, index) in grandkids" :key="person.name" v-show="!person.deleted">
                <ion-item @click="selectedGrandkid = person" :class="person.name === selectedGrandkid?.name ? 'selected' : ''">
                <ion-label>{{ person.name }}</ion-label>
                <ion-buttons slot="end">
                  <ion-button v-show="person.name === selectedGrandkid?.name" @click="incrementCount(person, index)" size="large">
                    <ion-icon slot="icon-only" :icon="addCircleSharp"></ion-icon>
                  </ion-button>
                  <ion-button v-show="person.name === selectedGrandkid?.name && person.giftCount > 0" @click="decrementCount(person)" size="large">
                    <ion-icon slot="icon-only" :icon="removeCircleSharp"></ion-icon>
                  </ion-button>
                  <ion-button v-for="x in person.giftCount" :key="x">
                    <ion-icon :icon="giftSharp"></ion-icon>
                  </ion-button>
                </ion-buttons>
              </ion-item>
              <ion-item-options>
                <ion-item-option color="danger" @click="toggleDelete(person)">
                  <ion-icon slot="icon-only" :icon="trashSharp"></ion-icon>
                </ion-item-option>
              </ion-item-options>
            </ion-item-sliding>

            <ion-item-sliding v-for="person in grandkids" :key="person.name" v-show="person.deleted">
              <ion-item>
                <ion-label style="text-decoration: line-through; color: lightgray">{{ person.name }}</ion-label>
              </ion-item>
              <ion-item-options>
                <ion-item-option color="danger" @click="toggleDelete(person)">
                  <ion-icon slot="icon-only" :icon="addCircleSharp"></ion-icon>
                </ion-item-option>
              </ion-item-options>
            </ion-item-sliding>
          </ion-list>
        </div>

        <!-- <div class="column">
          <ion-list>
            <ion-list-header>
              Kids (Home Gifts)
            </ion-list-header>
            <ion-item v-for="person in kids" :key="person">
              {{ person }}
            </ion-item>
          </ion-list>
        </div>

        <div class="column">
          <ion-list>
            <ion-list-header>
              Kids (Games)
            </ion-list-header>
            <ion-item v-for="person in reversedKids" :key="person">
              {{ person }}
            </ion-item>
          </ion-list>
        </div> -->
      </div>


    </ion-content>

  </ion-page>
</template>

<script setup lang="ts">
import { grandkidsData } from '@/grandkids';
import { kidsData } from '@/kids';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButtons, IonButton, IonIcon, IonItemSliding, IonItem, IonLabel, IonItemOptions, IonItemOption, IonListHeader, IonList } from '@ionic/vue';
import { addCircleSharp, giftSharp, removeCircleSharp, shuffleSharp, trashSharp } from 'ionicons/icons';
import { onMounted } from 'vue';
import { ref } from 'vue';

const grandkids = ref<any[]>([]);
const kids = ref<any[]>([]);
const reversedKids = ref<any[]>([]);

const selectedGrandkid = ref<any | null>(null);
const selectedKidHome = ref<any | null>(null);
const selectedKidGame = ref<any | null>(null);

onMounted(() => {
  loadData();
});

const loadData = () => {
  const storedGrandkids = localStorage.getItem('grandkids');
  grandkids.value = storedGrandkids ? JSON.parse(storedGrandkids) : grandkidsData.toSorted((a,b) => a.name.localeCompare(b.name));
  const storedKids = localStorage.getItem('kids');
  kids.value = storedKids ? JSON.parse(storedKids) : kidsData.toSorted((a,b) => a.name.localeCompare(b.name));
  const storedReversedKids = localStorage.getItem('reversedKids');
  reversedKids.value = storedReversedKids ? JSON.parse(storedReversedKids) : [...kids.value].reverse();
  selectFirsts();
};
  
const incrementCount = (list: any, currentIndex: number) => {
  const person = list.value[currentIndex];
  person.giftCount = (person.giftCount || 0) + 1;
  saveAll();
  selectedGrandkid.value = grandkids.value[Math.max(currentIndex + 1, grandkids.value.length - 1)];
};

const decrementCount = (person: any) => {
  person.giftCount = Math.max(0, (person.giftCount || 0) - 1);
  saveAll();
};

const toggleDelete = (person: any) => {
  person.deleted = !person.deleted;
  saveAll();
};

const shufflePeople = () => {
  if (confirm('Shuffle the lists?')) {
    grandkids.value = shuffleList(grandkids.value);
    kids.value = shuffleList(kids.value);
    reversedKids.value = [...kids.value].reverse();
    selectFirsts();
    saveAll();
  }
};

const selectFirsts = () => {
  selectedGrandkid.value = grandkids.value.length > 0 ? grandkids.value[0] : null;
  selectedKidHome.value = kids.value.length > 0 ? kids.value[0] : null;
  selectedKidGame.value = reversedKids.value.length > 0 ? reversedKids.value[0] : null;
};

const shuffleList = (list: any[]): any[] => {
  const shuffled = [...list];
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  return shuffled;
};

const saveAll = () => {
  localStorage.setItem('grandkids', JSON.stringify(grandkids.value));
  localStorage.setItem('kids', JSON.stringify(kids.value));
  localStorage.setItem('reversedKids', JSON.stringify(reversedKids.value));
  localStorage.setItem('selectedGrandkid', JSON.stringify(selectedGrandkid.value));
  localStorage.setItem('selectedKidHome', JSON.stringify(selectedKidHome.value));
  localStorage.setItem('selectedKidGame', JSON.stringify(selectedKidGame.value));
};

const deleteAll = () => {
  if (confirm('Delete all data?')) {
    localStorage.removeItem('grandkids');
    localStorage.removeItem('kids');
    localStorage.removeItem('reversedKids');
    loadData();
  }
};

</script>

<style scoped>
.row {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}
.column {
  flex:1;
  margin: 10px;
}
.selected {
  --background: rgb(55, 98, 176);
  --color: white;
  font-size: 3em;
  font-weight: bold;
  ion-button {
    zoom: 2.0;
  }
}
</style>

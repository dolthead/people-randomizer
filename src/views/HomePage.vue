<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="success">
        <ion-title>Gift Randomizer</ion-title>
        <ion-buttons slot="end">
          <ion-button icon-only color="light" @click="shufflePeople()" aria-label="Shuffle names">
            <ion-icon slot="icon-only" :icon="shuffleSharp"></ion-icon>
          </ion-button>
          <ion-button icon-only color="light" @click="deleteAll()" aria-label="Delete and start over">
            <ion-icon slot="icon-only" :icon="trashSharp"></ion-icon>
          </ion-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">

      <div class="row">

        <div class="column" v-for="(list, listNo) in lists" :key="listNo">
          <ion-list>
            <ion-list-header>{{ listLabels[listNo] }}</ion-list-header>

            <ion-item-sliding v-for="(person, index) in list" :key="person.name" v-show="!person.deleted">
                <ion-item @click="selectPerson(listNo, index)" :class="person.selected ? 'selected' : ''">
                <ion-label>{{ (index + 1) }}. {{ person.name }}</ion-label>
                <ion-buttons slot="end">
                  <ion-button v-show="person.selected" @click="incrementCount(listNo)" size="small">
                    <ion-icon slot="icon-only" :icon="addCircleSharp"></ion-icon>
                  </ion-button>
                  <!-- <ion-button v-show="person.selected && person.giftCount > 0" @click="decrementCount(listNo)" size="small">
                    <ion-icon slot="icon-only" :icon="removeCircleSharp"></ion-icon>
                  </ion-button> -->
                  <ion-button v-for="x in person.giftCount" :key="x" @click="decrementCount(person)" size="small">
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

            <ion-item-sliding v-for="person in list" :key="person.name" v-show="person.deleted">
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

      </div>

    </ion-content>

  </ion-page>
</template>


<script setup lang="ts">
import { grandkidsData } from '@/grandkids';
import { kidsData } from '@/kids';
import { IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButtons, IonButton, IonIcon, IonItemSliding, IonItem, IonLabel, IonItemOptions, IonItemOption, IonListHeader, IonList } from '@ionic/vue';
import { addCircleSharp, giftSharp, removeCircleSharp, shuffleSharp, trashSharp } from 'ionicons/icons';
import { nextTick, onMounted, toRaw } from 'vue';
import { ref } from 'vue';

const lists = ref<any[][]>([[], [], []]);
const listLabels = ref<string[]>(['Grandkids', 'Home Gifts', 'Games']);

onMounted(() => {
  loadData();
});

const loadData = () => {
  const storedLists = localStorage.getItem('lists');
  lists.value = storedLists ? JSON.parse(storedLists) 
    : [
      grandkidsData.toSorted((a,b) => a.name.localeCompare(b.name)),
      kidsData.toSorted((a,b) => a.name.localeCompare(b.name)),
      structuredClone(kidsData).toSorted((a,b) => b.name.localeCompare(a.name)),
    ];
  if (!storedLists) {
    selectFirsts();
  }
};

const selectPerson = (listNo: number, index: number) => {
  lists.value[listNo].forEach((p: any) => p.selected = false);
  lists.value[listNo][index].selected = true;
  saveAll();
};

const incrementCount = (listNo: number) => {
  const personIndex = lists.value[listNo].findIndex((p: any) => p.selected);
  lists.value[listNo][personIndex].giftCount += 1;
  const nextIndex = (lists.value[listNo][personIndex].giftCount % 2) === 1
    ? Math.min(personIndex + 1, lists.value[listNo].length - 1)
    : Math.max(personIndex - 1, 0);
  nextTick(() => {
    lists.value[listNo][personIndex].selected = false;
    lists.value[listNo][nextIndex].selected = true;
    nextTick(saveAll);
    // saveAll();
  });
};

const decrementCount = (person: any) => {
  person.giftCount = Math.max(0, (person.giftCount) - 1);
  saveAll();
};

const toggleDelete = (person: any) => {
  person.deleted = !person.deleted;
  saveAll();
};

const selectFirsts = () => {
  for (let i = 0; i < lists.value.length; i++) {
    for (let p = 0; p < lists.value[i].length; p++) {
      lists.value[i][p].selected = false;
    }
    if (lists.value[i].length > 0) {
      lists.value[i][0].selected = true;
    }
  }
};

const shufflePeople = () => {
  if (confirm('Shuffle the names?')) {
    lists.value[0] = shuffleList(lists.value[0]);
    lists.value[1] = shuffleList(lists.value[1]);
    lists.value[2] = structuredClone(toRaw(lists.value[1])).toReversed();
    selectFirsts();
    saveAll();
  }
};

const shuffleList = (list: any[]): any[] => {
  const shuffled = JSON.parse(JSON.stringify(list));
  for (let i = shuffled.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [shuffled[i], shuffled[j]] = [shuffled[j], shuffled[i]];
  }
  for (let p = 0; p < shuffled.length; p++) {
    shuffled[p].selected = false;
    shuffled[p].giftCount = 0;
  }
  return shuffled;
};

const saveAll = () => {
  localStorage.setItem('lists', JSON.stringify(lists.value));
};

const deleteAll = () => {
  if (confirm('Delete all data and start over?')) {
    localStorage.removeItem('lists');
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
  font-size: 2em;
  font-weight: bold;
  ion-button {
    zoom: 1.5;
  }
}
ion-list-header {
  font-size: 1.2em;
  font-weight: bold;
}
</style>

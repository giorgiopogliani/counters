<script lang="ts" setup>
interface Counter {
  id: string;
  name: string;
  count: number;
  color: string;
}

const PRESET_COLORS = [
  '#ef4444', // red
  '#f97316', // orange
  '#eab308', // yellow
  '#22c55e', // green
  '#3b82f6', // blue
  '#8b5cf6', // purple
  '#ec4899', // pink
  '#6b7280', // gray
];

const route = useRoute();
const router = useRouter();

// Parse counters from URL query string
function parseCountersFromUrl(): Counter[] {
  const data = route.query.d as string | undefined;
  if (!data) return [];
  try {
    return JSON.parse(atob(data));
  } catch {
    return [];
  }
}

// Encode counters to URL query string
function encodeCountersToUrl(data: Counter[]) {
  if (data.length === 0) {
    router.replace({ query: {} });
  } else {
    router.replace({ query: { d: btoa(JSON.stringify(data)) } });
  }
}

const counters = ref<Counter[]>(parseCountersFromUrl());

// Sync to URL whenever counters change
watch(counters, (val) => {
  encodeCountersToUrl(val);
}, { deep: true });

// Edit mode toggle
const editMode = ref(false);

// Drag state
const draggedIndex = ref<number | null>(null);

function createCounter() {
  counters.value.push({
    id: crypto.randomUUID(),
    name: 'New Counter',
    count: 0,
    color: PRESET_COLORS[Math.floor(Math.random() * PRESET_COLORS.length)],
  });
}

function deleteCounter(id: string) {
  const index = counters.value.findIndex((c) => c.id === id);
  if (index !== -1) {
    counters.value.splice(index, 1);
  }
}

function increment(id: string) {
  const counter = counters.value.find((c) => c.id === id);
  if (counter) counter.count++;
}

function decrement(id: string) {
  const counter = counters.value.find((c) => c.id === id);
  if (counter) counter.count--;
}

// Drag and drop handlers
function onDragStart(index: number) {
  draggedIndex.value = index;
}

function onDragOver(e: DragEvent, index: number) {
  e.preventDefault();
  if (draggedIndex.value === null || draggedIndex.value === index) return;

  const item = counters.value[draggedIndex.value];
  counters.value.splice(draggedIndex.value, 1);
  counters.value.splice(index, 0, item);
  draggedIndex.value = index;
}

function onDragEnd() {
  draggedIndex.value = null;
}
</script>

<template>
  <div class="min-h-screen bg-background p-4 md:p-8">
    <div class="mx-auto max-w-xl">
      <div class="mb-6 flex items-center justify-between">
        <h1 class="text-2xl font-bold">Counters</h1>
        <Button 
          variant="ghost" 
          size="icon"
          :class="editMode ? 'text-primary' : 'text-muted-foreground'"
          @click="editMode = !editMode"
        >
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M12 20h9"/><path d="M16.376 3.622a1 1 0 0 1 3.002 3.002L7.368 18.635a2 2 0 0 1-.855.506l-2.872.838a.5.5 0 0 1-.62-.62l.838-2.872a2 2 0 0 1 .506-.854z"/>
          </svg>
        </Button>
      </div>

      <div v-if="counters.length === 0" class="text-center text-muted-foreground py-12">
        No counters yet. Click "Add Counter" to create one.
      </div>

      <div class="flex flex-col gap-3">
        <Card
          v-for="(counter, index) in counters"
          :key="counter.id"
          class="relative overflow-hidden"
          :class="{ 'opacity-50': draggedIndex === index }"
          :draggable="editMode"
          @dragstart="onDragStart(index)"
          @dragover="(e) => onDragOver(e, index)"
          @dragend="onDragEnd"
        >
          <!-- Color bar on left side -->
          <div
            class="absolute left-0 top-0 bottom-0 w-1.5"
            :style="{ backgroundColor: counter.color }"
          />

          <CardContent class="pl-5 py-4">
            <div class="flex items-center gap-3">
              <!-- Drag handle (edit mode only) -->
              <div 
                v-if="editMode"
                class="cursor-grab text-muted-foreground hover:text-foreground select-none"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="9" cy="5" r="1"/><circle cx="9" cy="12" r="1"/><circle cx="9" cy="19" r="1"/>
                  <circle cx="15" cy="5" r="1"/><circle cx="15" cy="12" r="1"/><circle cx="15" cy="19" r="1"/>
                </svg>
              </div>

              <!-- Name (editable input in edit mode, plain text otherwise) -->
              <Input
                v-if="editMode"
                v-model="counter.name"
                class="flex-1 border-none shadow-none focus-visible:ring-0 px-0 text-base font-medium"
                placeholder="Counter name"
              />
              <span v-else class="flex-1 text-base font-medium">{{ counter.name }}</span>

              <!-- Count controls -->
              <div class="flex items-center gap-2">
                <Button variant="outline" size="icon" class="h-8 w-8" @click="decrement(counter.id)">
                  -
                </Button>
                <span class="w-12 text-center font-mono text-lg font-semibold">
                  {{ counter.count }}
                </span>
                <Button variant="outline" size="icon" class="h-8 w-8" @click="increment(counter.id)">
                  +
                </Button>
              </div>

              <!-- Delete button (edit mode only) -->
              <Button 
                v-if="editMode"
                variant="ghost" 
                size="icon" 
                class="h-8 w-8 text-muted-foreground hover:text-destructive" 
                @click="deleteCounter(counter.id)"
              >
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/>
                </svg>
              </Button>
            </div>

            <!-- Color picker (edit mode only) -->
            <div v-if="editMode" class="mt-3 flex gap-2 pl-7">
              <button
                v-for="color in PRESET_COLORS"
                :key="color"
                class="h-5 w-5 rounded-full border-2 transition-transform hover:scale-110"
                :class="counter.color === color ? 'border-foreground scale-110' : 'border-transparent'"
                :style="{ backgroundColor: color }"
                @click="counter.color = color"
              />
            </div>
          </CardContent>
        </Card>

        <!-- Add counter button -->
        <Button variant="outline" class="w-full border-dashed" @click="createCounter">
          + Add Counter
        </Button>
      </div>
    </div>
  </div>
</template>

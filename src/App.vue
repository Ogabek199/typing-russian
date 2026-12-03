<script setup>
/**
 * Rus tilida yozish trenajyori
 * QWERTY klaviaturada ЙЦУКЕН harflarini event.code orqali o‘rgatadi.
 */
import {
  computed,
  defineComponent,
  h,
  onMounted,
  onUnmounted,
  ref,
  watch,
} from 'vue'

/* ========== Jismoniy tugma → rus harfi xaritasi ========== */
const CODE_TO_RU = {
  Backquote: 'ё',
  KeyQ: 'й',
  KeyW: 'ц',
  KeyE: 'у',
  KeyR: 'к',
  KeyT: 'е',
  KeyY: 'н',
  KeyU: 'г',
  KeyI: 'ш',
  KeyO: 'щ',
  KeyP: 'з',
  BracketLeft: 'х',
  BracketRight: 'ъ',
  KeyA: 'ф',
  KeyS: 'ы',
  KeyD: 'в',
  KeyF: 'а',
  KeyG: 'п',
  KeyH: 'р',
  KeyJ: 'о',
  KeyK: 'л',
  KeyL: 'д',
  Semicolon: 'ж',
  Quote: 'э',
  KeyZ: 'я',
  KeyX: 'ч',
  KeyC: 'с',
  KeyV: 'м',
  KeyB: 'и',
  KeyN: 'т',
  KeyM: 'ь',
  Comma: 'б',
  Period: 'ю',
  Slash: '.',
  Space: ' ',
  Minus: '-',
  Equal: '=',
}

/* Lotin yorlig‘i (ekranda kichik harf sifatida) */
const CODE_TO_LATIN = {
  Backquote: '`',
  KeyQ: 'q',
  KeyW: 'w',
  KeyE: 'e',
  KeyR: 'r',
  KeyT: 't',
  KeyY: 'y',
  KeyU: 'u',
  KeyI: 'i',
  KeyO: 'o',
  KeyP: 'p',
  BracketLeft: '[',
  BracketRight: ']',
  KeyA: 'a',
  KeyS: 's',
  KeyD: 'd',
  KeyF: 'f',
  KeyG: 'g',
  KeyH: 'h',
  KeyJ: 'j',
  KeyK: 'k',
  KeyL: 'l',
  Semicolon: ';',
  Quote: "'",
  KeyZ: 'z',
  KeyX: 'x',
  KeyC: 'c',
  KeyV: 'v',
  KeyB: 'b',
  KeyN: 'n',
  KeyM: 'm',
  Comma: ',',
  Period: '.',
  Slash: '/',
  Space: 'space',
  Minus: '-',
  Equal: '=',
}

/* Shift bilan maxsus belgilar (rus tartibida) */
const CODE_TO_RU_SHIFT = {
  Slash: ',',
  Minus: '_',
  Equal: '+',
  Backquote: 'Ё',
}

/* Ekrandagi klaviatura qatorlari */
const KEYBOARD_ROWS = [
  [
    'Backquote',
    'KeyQ',
    'KeyW',
    'KeyE',
    'KeyR',
    'KeyT',
    'KeyY',
    'KeyU',
    'KeyI',
    'KeyO',
    'KeyP',
    'BracketLeft',
    'BracketRight',
  ],
  [
    'KeyA',
    'KeyS',
    'KeyD',
    'KeyF',
    'KeyG',
    'KeyH',
    'KeyJ',
    'KeyK',
    'KeyL',
    'Semicolon',
    'Quote',
  ],
  [
    'KeyZ',
    'KeyX',
    'KeyC',
    'KeyV',
    'KeyB',
    'KeyN',
    'KeyM',
    'Comma',
    'Period',
    'Slash',
  ],
  ['Space'],
]

/* F va J — uy qatori chiziqchalari (а, о) */
const HOME_KEYS = new Set(['KeyF', 'KeyJ'])

/* ========== Darslar ========== */
const LESSONS = [
  {
    id: 'home',
    title: 'Asosiy qator',
    description: 'Ф Ы В А П Р О Л Д Ж Э',
    texts: [
      'аа оо фф жж вв лл дд ыы пп рр ээ',
      'ао ол лд дж жэ эж жд дл ло оа',
      'фа пы вы ал ор од ол аж эж',
      'влады продал пароль',
      'аоао оаоа фыва олдж',
    ],
  },
  {
    id: 'top',
    title: 'Yuqori qator',
    description: 'Й Ц У К Е Н Г Ш Щ З Х Ъ',
    texts: [
      'йй цц уу кк ее нн гг шш щщ зз хх ъъ',
      'йцукен гшщзхъ',
      'кук еге нег шгш зхз',
      'книга урок щенок',
      'нужен хороший урок',
    ],
  },
  {
    id: 'bottom',
    title: 'Pastki qator',
    description: 'Я Ч С М И Т Ь Б Ю',
    texts: [
      'яя чч сс мм ии тт ьь бб юю',
      'ясч сми тьб юб',
      'час миг быть',
      'место чисто',
      'я часто думаю',
    ],
  },
  {
    id: 'words',
    title: 'So‘zlar va jumlalar',
    description: 'Barcha qatorlar birgalikda',
    texts: [
      'привет как дела',
      'я учу русский язык',
      'сегодня хорошая погода',
      'пожалуйста повторите еще раз',
      'книга лежит на столе рядом с лампой',
      'мы читаем текст и пишем слова',
    ],
  },
]

/* ========== Yordamchi funksiyalar ========== */
function resolveRussianChar(code, shiftKey, capsLock) {
  if (code === 'Space') return ' '

  if (shiftKey && CODE_TO_RU_SHIFT[code]) {
    return CODE_TO_RU_SHIFT[code]
  }

  const base = CODE_TO_RU[code]
  if (!base) return null

  // Harflar uchun Shift/CapsLock registrni almashtiradi
  const isLetter = /[а-яё]/i.test(base)
  if (!isLetter) return base

  const upper = shiftKey !== capsLock
  return upper ? base.toUpperCase() : base
}

function findCodeForChar(char) {
  if (char === ' ') return 'Space'
  if (char === ',') return 'Slash'
  if (char === '_') return 'Minus'
  if (char === '+') return 'Equal'

  const lower = char.toLowerCase()
  for (const [code, ru] of Object.entries(CODE_TO_RU)) {
    if (ru === lower) return code
  }
  if (lower === 'ё') return 'Backquote'
  return null
}

function needsShift(char) {
  if (char === ',' || char === '_' || char === '+') return true
  if (char === 'Ё') return true
  return /[А-ЯЁ]/.test(char)
}

function readStoredTheme() {
  if (typeof window === 'undefined') return 'system'
  return localStorage.getItem('ru-typing-theme') || 'system'
}

function systemPrefersDark() {
  return window.matchMedia('(prefers-color-scheme: dark)').matches
}

function resolveIsDark(preference) {
  if (preference === 'dark') return true
  if (preference === 'light') return false
  return systemPrefersDark()
}

/* ========== Kichik komponentlar (bitta faylda) ========== */
const StatItem = defineComponent({
  name: 'StatItem',
  props: {
    label: { type: String, required: true },
    value: { type: [String, Number], required: true },
  },
  setup(props) {
    return () =>
      h('div', { class: 'min-w-[4.5rem] text-center' }, [
        h(
          'div',
          { class: 'text-xl font-semibold tabular-nums tracking-tight text-fg sm:text-2xl' },
          String(props.value),
        ),
        h(
          'div',
          { class: 'mt-0.5 text-[0.7rem] uppercase tracking-[0.14em] text-muted' },
          props.label,
        ),
      ])
  },
})

const KeyCap = defineComponent({
  name: 'KeyCap',
  props: {
    code: { type: String, required: true },
    hint: { type: Boolean, default: false },
    error: { type: Boolean, default: false },
    wide: { type: Boolean, default: false },
  },
  setup(props) {
    return () => {
      const ru = CODE_TO_RU[props.code] ?? ''
      const latin = CODE_TO_LATIN[props.code] ?? ''
      const isHome = HOME_KEYS.has(props.code)
      const isSpace = props.code === 'Space' || props.wide

      // Faol tugma: invert (fg/bg) + biroz ko‘tarilish
      const classes = [
        'relative flex select-none flex-col items-center justify-center border border-line',
        'transition-[transform,background-color,color,border-color] duration-150',
        'rounded-[10px]',
        isSpace ? 'h-12 sm:h-14' : 'h-11 w-9 sm:h-12 sm:w-11 md:w-12',
        props.error
          ? 'flash-error'
          : props.hint
            ? 'bg-fg text-bg -translate-y-[3px]'
            : 'bg-key text-fg',
      ]
        .filter(Boolean)
        .join(' ')

      // Probel: Tailwind arbitrary width ishonchsiz bo‘lishi mumkin — inline style
      const style = isSpace
        ? { width: 'min(92vw, 28rem)', maxWidth: '100%' }
        : undefined

      return h('div', { class: classes, style, 'data-code': props.code }, [
        isSpace
          ? h(
              'span',
              {
                class: [
                  'text-[0.65rem] uppercase tracking-[0.2em]',
                  props.hint ? 'text-bg' : 'text-muted',
                ].join(' '),
              },
              'probel',
            )
          : h('span', { class: 'text-base font-semibold leading-none sm:text-lg' }, ru.toUpperCase()),
        !isSpace &&
          h(
            'span',
            {
              class: [
                'mt-0.5 text-[0.6rem] uppercase leading-none',
                props.hint ? 'text-bg' : 'text-muted',
              ].join(' '),
            },
            latin,
          ),
        isHome &&
          h('span', {
            class: [
              'absolute bottom-1 left-1/2 h-0.5 w-3 -translate-x-1/2 rounded-full',
              props.hint ? 'bg-bg' : 'bg-muted',
            ].join(' '),
          }),
      ])
    }
  },
})

/* ========== Asosiy holat ========== */
const STORAGE_PROGRESS = 'ru-typing-progress'

function loadProgress() {
  try {
    const raw = localStorage.getItem(STORAGE_PROGRESS)
    if (!raw) return null
    return JSON.parse(raw)
  } catch {
    return null
  }
}

const saved = typeof window !== 'undefined' ? loadProgress() : null

const themePref = ref(readStoredTheme())
const darkMode = ref(resolveIsDark(themePref.value))

const hintsOn = ref(saved?.hintsOn ?? true)
const lessonIndex = ref(
  Math.min(Math.max(0, saved?.lessonIndex ?? 0), LESSONS.length - 1),
)
const textIndex = ref(Math.max(0, saved?.textIndex ?? 0))
const cursor = ref(Math.max(0, saved?.cursor ?? 0))
const errors = ref(saved?.errors ?? 0)
const correctStrokes = ref(saved?.correctStrokes ?? 0)
const totalStrokes = ref(saved?.totalStrokes ?? 0)
const startedAt = ref(saved?.startedAt ?? null)
const finishedAt = ref(saved?.finishedAt ?? null)
const finished = ref(saved?.finished ?? false)
const errorCode = ref(null)
const nowTick = ref(Date.now())

let errorTimer = null
let tickTimer = null
let saveTimer = null

function saveProgress() {
  const payload = {
    hintsOn: hintsOn.value,
    lessonIndex: lessonIndex.value,
    textIndex: textIndex.value,
    cursor: cursor.value,
    errors: errors.value,
    correctStrokes: correctStrokes.value,
    totalStrokes: totalStrokes.value,
    startedAt: startedAt.value,
    finishedAt: finishedAt.value,
    finished: finished.value,
  }
  localStorage.setItem(STORAGE_PROGRESS, JSON.stringify(payload))
}

function scheduleSave() {
  clearTimeout(saveTimer)
  saveTimer = setTimeout(saveProgress, 80)
}

const currentLesson = computed(() => LESSONS[lessonIndex.value])
const currentText = computed(
  () => currentLesson.value.texts[textIndex.value % currentLesson.value.texts.length],
)
const targetChar = computed(() => currentText.value[cursor.value] ?? null)
const hintCode = computed(() => (targetChar.value ? findCodeForChar(targetChar.value) : null))
const hintLatin = computed(() => {
  if (!hintCode.value) return ''
  const label = CODE_TO_LATIN[hintCode.value] ?? ''
  return label === 'space' ? 'Space' : label.toUpperCase()
})

const elapsedMinutes = computed(() => {
  if (!startedAt.value) return 0
  const end = finished.value ? (finishedAt.value ?? nowTick.value) : nowTick.value
  return Math.max((end - startedAt.value) / 60000, 1 / 60000)
})

const wpm = computed(() => {
  if (!startedAt.value) return 0
  // nowTick — jonli WPM yangilanishi uchun
  void nowTick.value
  const words = correctStrokes.value / 5
  return Math.round(words / elapsedMinutes.value)
})

const accuracy = computed(() => {
  if (totalStrokes.value === 0) return 100
  return Math.max(0, Math.round((correctStrokes.value / totalStrokes.value) * 100))
})

const progress = computed(() => {
  if (!currentText.value.length) return 0
  return Math.round((cursor.value / currentText.value.length) * 100)
})

function applyTheme(preference) {
  const root = document.documentElement
  if (preference === 'system') {
    root.removeAttribute('data-theme')
  } else {
    root.setAttribute('data-theme', preference)
  }
  localStorage.setItem('ru-typing-theme', preference)
  darkMode.value = resolveIsDark(preference)
}

function toggleTheme() {
  // Joriy ko‘rinishni invert qilib aniq light/dark saqlaymiz
  const next = darkMode.value ? 'light' : 'dark'
  themePref.value = next
  applyTheme(next)
}

function resetExercise({ keepLesson = true } = {}) {
  if (!keepLesson) {
    textIndex.value = 0
  }
  cursor.value = 0
  errors.value = 0
  correctStrokes.value = 0
  totalStrokes.value = 0
  startedAt.value = null
  finishedAt.value = null
  finished.value = false
  errorCode.value = null
}

function selectLesson(index) {
  lessonIndex.value = index
  textIndex.value = 0
  resetExercise()
}

function nextLesson() {
  if (lessonIndex.value < LESSONS.length - 1) {
    selectLesson(lessonIndex.value + 1)
  } else {
    // Oxirgi dars — matnlarni aylantiramiz
    textIndex.value = (textIndex.value + 1) % currentLesson.value.texts.length
    resetExercise()
  }
}

function nextTextInLesson() {
  textIndex.value = (textIndex.value + 1) % currentLesson.value.texts.length
  resetExercise()
}

function flashError(code) {
  errorCode.value = code
  clearTimeout(errorTimer)
  errorTimer = setTimeout(() => {
    errorCode.value = null
  }, 350)
}

function handleKeydown(event) {
  // Input/select ichida ishlamasin
  const tag = event.target?.tagName
  if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return

  // Tugatilgandan keyin Enter — qayta boshlash
  if (finished.value) {
    if (event.code === 'Enter') {
      event.preventDefault()
      nextTextInLesson()
    }
    return
  }

  // Faqat xaritalangan tugmalar
  if (!(event.code in CODE_TO_RU) && event.code !== 'Space') {
    return
  }

  // Brauzer qisqa tugmalarini bloklash (masalan, /)
  if (event.code in CODE_TO_RU || event.code === 'Space') {
    event.preventDefault()
  }

  const caps = event.getModifierState?.('CapsLock') ?? false
  const typed = resolveRussianChar(event.code, event.shiftKey, caps)
  if (typed == null) return

  if (!startedAt.value) {
    startedAt.value = Date.now()
  }

  totalStrokes.value += 1
  const expected = targetChar.value

  if (typed === expected) {
    correctStrokes.value += 1
    cursor.value += 1

    if (cursor.value >= currentText.value.length) {
      finished.value = true
      finishedAt.value = Date.now()
    }
  } else {
    errors.value += 1
    flashError(event.code)
  }
}

let schemeMq = null
let onSchemeChange = null

onMounted(() => {
  applyTheme(themePref.value)
  window.addEventListener('keydown', handleKeydown)

  // Tizim mavzusi o‘zgarsa (faqat system rejimida)
  schemeMq = window.matchMedia('(prefers-color-scheme: dark)')
  onSchemeChange = () => {
    if (themePref.value === 'system') {
      darkMode.value = systemPrefersDark()
    }
  }
  schemeMq.addEventListener?.('change', onSchemeChange)

  tickTimer = setInterval(() => {
    if (startedAt.value && !finished.value) nowTick.value = Date.now()
  }, 1000)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
  schemeMq?.removeEventListener?.('change', onSchemeChange)
  clearTimeout(errorTimer)
  clearTimeout(saveTimer)
  clearInterval(tickTimer)
  saveProgress()
})

watch(themePref, (v) => applyTheme(v))

// Refreshdan keyin davom ettirish uchun holatni saqlash
watch(
  [
    hintsOn,
    lessonIndex,
    textIndex,
    cursor,
    errors,
    correctStrokes,
    totalStrokes,
    startedAt,
    finishedAt,
    finished,
  ],
  scheduleSave,
  { deep: false },
)
</script>

<template>
  <div class="mx-auto flex min-h-screen max-w-5xl flex-col bg-bg px-4 py-8 text-fg sm:px-6 sm:py-10">
    <!-- Sarlavha -->
    <header class="mb-10 flex flex-wrap items-start justify-between gap-4">
      <div>
        <p class="text-xs font-medium uppercase tracking-[0.22em] text-muted">Trenajyor</p>
        <h1 class="mt-2 text-3xl font-bold tracking-tight sm:text-4xl">
          Рус
          <span class="font-medium text-muted">· yozish</span>
        </h1>
        <p class="mt-2 max-w-md text-sm leading-relaxed text-muted">
          Ingliz QWERTY klaviaturada rus harflarini qaysi tugma berishini o‘rganing.
        </p>
      </div>

      <div class="flex items-center gap-2">
        <button
          type="button"
          class="rounded-[10px] border border-line px-3 py-2 text-sm font-medium transition-[transform,background-color,color] duration-150"
          :class="
            hintsOn
              ? 'bg-fg text-bg -translate-y-[3px]'
              : 'bg-key text-fg hover:-translate-y-[3px]'
          "
          :aria-pressed="hintsOn"
          @click="hintsOn = !hintsOn"
        >
          {{ hintsOn ? 'Maslahat: yoqiq' : 'Maslahat: o‘chiq' }}
        </button>
        <button
          type="button"
          class="rounded-[10px] border border-line bg-key px-3 py-2 text-sm font-medium text-fg transition-[transform,background-color,color] duration-150 hover:-translate-y-[3px]"
          @click="toggleTheme"
        >
          {{ darkMode ? 'Yorug‘' : 'Qorong‘i' }}
        </button>
      </div>
    </header>

    <!-- Darslar -->
    <nav class="mb-8 flex flex-wrap gap-2" aria-label="Darslar">
      <button
        v-for="(lesson, index) in LESSONS"
        :key="lesson.id"
        type="button"
        class="rounded-[999px] border border-line px-4 py-2 text-sm font-medium transition-[transform,background-color,color] duration-150"
        :class="
          index === lessonIndex
            ? 'bg-fg text-bg -translate-y-[3px]'
            : 'bg-key text-fg hover:-translate-y-[3px]'
        "
        @click="selectLesson(index)"
      >
        {{ index + 1 }}. {{ lesson.title }}
      </button>
    </nav>

    <p class="mb-6 text-sm text-muted">
      {{ currentLesson.description }}
    </p>

    <!-- Statistika -->
    <section
      class="mb-8 flex flex-wrap items-center justify-between gap-4 border-y border-line py-4"
    >
      <div class="flex flex-wrap gap-6 sm:gap-8">
        <StatItem label="so‘z/daq" :value="wpm" />
        <StatItem label="aniqlik" :value="`${accuracy}%`" />
        <StatItem label="xatolar" :value="errors" />
        <StatItem label="progress" :value="`${progress}%`" />
      </div>
      <button
        type="button"
        class="text-sm font-medium text-muted underline-offset-4 transition-colors duration-150 hover:text-fg hover:underline"
        @click="resetExercise()"
      >
        Qayta boshlash
      </button>
    </section>

    <!-- Mashq matni -->
    <section class="mb-6">
      <div
        class="rounded-[16px] border border-line bg-key px-4 py-8 text-xl leading-relaxed tracking-wide sm:px-8 sm:text-2xl"
        aria-live="polite"
      >
        <span
          v-for="(ch, i) in currentText"
          :key="`${textIndex}-${i}`"
          :class="[
            i < cursor ? 'text-muted' : '',
            i === cursor
              ? 'char-current rounded-[4px] bg-fg px-0.5 text-bg'
              : '',
            i > cursor ? 'text-fg' : '',
          ]"
        >{{ ch === ' ' ? '␣' : ch }}</span>
      </div>
    </section>

    <!-- Ko‘rsatma -->
    <section class="mb-8 min-h-[2rem] text-center">
      <p v-if="finished" class="text-base font-medium text-fg">
        Dars tugadi —
        <button
          type="button"
          class="rounded-[10px] border border-line bg-fg px-2 py-0.5 text-bg transition-[transform] duration-150 hover:-translate-y-[3px]"
          @click="nextLesson"
        >
          Keyingi dars
        </button>
        <span class="text-muted"> · Enter — qayta boshlash</span>
      </p>
      <p v-else-if="hintsOn && targetChar" class="text-base text-fg">
        Bosing:
        <span
          class="mx-1 inline-flex -translate-y-[3px] items-center gap-2 rounded-[10px] border border-line bg-fg px-2 py-0.5 font-semibold text-bg transition-[transform] duration-150"
        >
          {{ hintLatin }}
          <span class="font-normal text-bg">→</span>
          {{ targetChar === ' ' ? 'probel' : targetChar }}
          <span v-if="needsShift(targetChar)" class="text-xs font-normal text-bg">(+Shift)</span>
        </span>
      </p>
      <p v-else-if="!hintsOn" class="text-sm text-muted">Maslahat o‘chirilgan — o‘zingiz toping</p>
    </section>

    <!-- Ekrandagi klaviatura -->
    <section class="mt-auto" aria-label="ЙЦУКЕН klaviatura">
      <div class="flex flex-col items-center gap-1.5 sm:gap-2">
        <div
          v-for="(row, rowIndex) in KEYBOARD_ROWS"
          :key="rowIndex"
          class="flex flex-wrap justify-center gap-1 sm:gap-1.5"
          :class="rowIndex === 1 ? 'sm:pl-4' : rowIndex === 2 ? 'sm:pl-8' : ''"
        >
          <KeyCap
            v-for="code in row"
            :key="code"
            :code="code"
            :wide="code === 'Space'"
            :hint="hintsOn && !finished && hintCode === code"
            :error="errorCode === code"
          />
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import jsPDF from 'jspdf'
import html2canvas from 'html2canvas'

// --- STATE MANAGEMENT ---
const currentUser = ref(null) // Holds { firstName, lastName, mi }
const loginForm = ref({ firstName: '', lastName: '', mi: '' })

const quizStarted = ref(false)
const quizFinished = ref(false)
const currentQuestionIndex = ref(0)
const score = ref(0)
const certExportRef = ref(null)

// --- QUIZ DATA ---
const questions = [
  { q: "Which HTML tag is used for the largest heading?", a: "<h1>", options: ["<h6>", "<h1>", "<head>"] },
  { q: "Which property is used to change background color in CSS?", a: "background-color", options: ["color", "bg", "background-color"] },
  { q: "What does 'JS' stand for?", a: "JavaScript", options: ["JustScript", "JavaSource", "JavaScript"] },
  { q: "Which keyword is used to declare a variable in modern JS?", a: "let", options: ["var", "let", "define"] },
  { q: "What is the correct way to write an arrow function?", a: "() => {}", options: ["function()", "=> {}", "() => {}"] }
]

// --- METHODS ---
const login = () => {
  if (loginForm.value.firstName && loginForm.value.lastName) {
    currentUser.value = { ...loginForm.value }
  }
}

const logout = () => {
  currentUser.value = null
  restartQuiz()
  loginForm.value = { firstName: '', lastName: '', mi: '' }
}

const handleAnswer = (selected) => {
  if (selected === questions[currentQuestionIndex.value].a) score.value++
  if (currentQuestionIndex.value < questions.length - 1) {
    currentQuestionIndex.value++
  } else {
    quizFinished.value = true
  }
}

const restartQuiz = () => {
  quizStarted.value = false
  quizFinished.value = false
  currentQuestionIndex.value = 0
  score.value = 0
}

const fullName = computed(() => {
  if (!currentUser.value) return ''
  const mi = currentUser.value.mi ? ` ${currentUser.value.mi.trim().replace('.', '')}. ` : ' '
  return `${currentUser.value.firstName}${mi}${currentUser.value.lastName}`
})

const downloadPDF = async () => {
  const element = certExportRef.value
  const canvas = await html2canvas(element, { scale: 3 })
  const imgData = canvas.toDataURL('image/png')
  const pdf = new jsPDF('l', 'mm', 'a4')
  pdf.addImage(imgData, 'PNG', 0, 0, 297, 210)
  pdf.save(`Cert_${currentUser.value.lastName}.pdf`)
}
</script>

<template>
  <div class="lms-app">
    <div v-if="!currentUser" class="login-overlay">
      <div class="login-card">
        <div class="studio-logo">OWG</div>
        <h2>Academy Login</h2>
        <p>Enter your legal name for the certificate</p>
        <input v-model="loginForm.firstName" placeholder="First Name" />
        <div class="row">
            <input v-model="loginForm.mi" placeholder="M.I." maxlength="1" class="mi" />
            <input v-model="loginForm.lastName" placeholder="Last Name" class="grow" />
        </div>
        <button @click="login" :disabled="!loginForm.firstName || !loginForm.lastName">Enter Academy</button>
      </div>
    </div>

    <div v-else class="dashboard">
      <nav class="top-nav">
        <span class="brand">Other Wordly Games Academy</span>
        <div class="user-pill">
          <span>Student: <strong>{{ fullName }}</strong></span>
          <button @click="logout" class="logout-link">Logout</button>
        </div>
      </nav>

      <main class="main-content">
        <div v-if="!quizStarted && !quizFinished" class="assessment-card">
          <h1>Junior Developer Certification</h1>
          <p>This assessment verifies your knowledge of core web technologies.</p>
          <div class="requirements">
            <span>📝 5 Questions</span>
            <span>🎯 Pass: 3/5</span>
          </div>
          <button @click="quizStarted = true" class="btn-start">Begin Assessment</button>
        </div>

        <div v-else-if="quizStarted && !quizFinished" class="quiz-box">
          <div class="q-header">Question {{ currentQuestionIndex + 1 }} / 5</div>
          <h3>{{ questions[currentQuestionIndex].q }}</h3>
          <div class="options-grid">
            <button v-for="opt in questions[currentQuestionIndex].options" :key="opt" @click="handleAnswer(opt)">
              {{ opt }}
            </button>
          </div>
        </div>

        <div v-else-if="quizFinished" class="results-container">
          <div class="feedback-card">
            <h2>Your Score: {{ score }} / 5</h2>
            <div v-if="score >= 3" class="status pass">PASS</div>
            <div v-else class="status fail">FAIL</div>
            
            <p v-if="score >= 3">Congratulations {{ currentUser.firstName }}! You have earned your certificate.</p>
            <p v-else>You didn't reach the required 3 points. Please review the material and try again.</p>
            
            <div class="actions">
              <button v-if="score >= 3" @click="downloadPDF" class="btn-download">Download PDF Certificate</button>
              <button @click="restartQuiz" class="btn-retry">Restart Quiz</button>
            </div>
          </div>

          <div v-if="score >= 3" class="off-screen">
             <div ref="certExportRef" class="cert-printable">
                <div class="cert-border-gold">
                   <div class="cert-inner">
                      <p class="academy-header">Other Wordly Games Studio Academy</p>
                      <h1>CERTIFICATE OF ACHIEVEMENT</h1>
                      <p class="text-light">This is to officially recognize that</p>
                      <h2 class="user-name">{{ fullName }}</h2>
                      <p class="text-light">has demonstrated mastery and is hereby certified as a</p>
                      <h3 class="role-display">Junior Web Developer</h3>
                      <div class="seal">OWG Certified</div>
                      <p class="date">Issued: {{ new Date().toLocaleDateString() }}</p>
                   </div>
                </div>
             </div>
          </div>
        </div>
      </main>
    </div>
  </div>
</template>

<style scoped>
/* Scoped CSS for the LMS experience */
.lms-app { min-height: 100vh; background: #0f172a; color: #f8fafc; font-family: 'Inter', sans-serif; }

/* Login */
.login-overlay { position: fixed; inset: 0; background: #0f172a; display: flex; align-items: center; justify-content: center; z-index: 100; }
.login-card { background: #1e293b; padding: 40px; border-radius: 16px; width: 100%; max-width: 400px; text-align: center; border: 1px solid #334155; }
.studio-logo { font-weight: 900; font-size: 2rem; color: #38bdf8; margin-bottom: 1rem; }
.row { display: flex; gap: 10px; margin-top: 10px; }
.mi { width: 60px; text-align: center; }
.grow { flex-grow: 1; }
input { width: 100%; padding: 12px; background: #0f172a; border: 1px solid #334155; color: white; border-radius: 8px; margin-bottom: 10px; }
button { width: 100%; padding: 14px; background: #38bdf8; border: none; border-radius: 8px; color: #0f172a; font-weight: bold; cursor: pointer; }
button:disabled { background: #475569; cursor: not-allowed; }

/* Navigation */
.top-nav { display: flex; justify-content: space-between; padding: 1rem 2rem; background: #1e293b; border-bottom: 1px solid #334155; }
.user-pill { display: flex; gap: 15px; align-items: center; font-size: 0.9rem; }
.logout-link { background: none; color: #94a3b8; width: auto; padding: 0; font-size: 0.8rem; text-decoration: underline; }

/* Quiz Layout */
.main-content { max-width: 800px; margin: 40px auto; padding: 0 20px; }
.assessment-card, .quiz-box, .feedback-card { background: #1e293b; padding: 40px; border-radius: 12px; text-align: center; }
.options-grid { display: grid; gap: 10px; margin-top: 20px; }
.options-grid button { background: #334155; color: white; }
.options-grid button:hover { background: #38bdf8; color: #0f172a; }

/* Certificate Print Design */
.off-screen { position: absolute; left: -9999px; top: 0; }
.cert-printable { width: 297mm; height: 210mm; background: white; color: #0f172a; padding: 20mm; box-sizing: border-box; }
.cert-border-gold { border: 15px double #38bdf8; height: 100%; padding: 10px; }
.cert-inner { border: 2px solid #334155; height: 100%; display: flex; flex-direction: column; justify-content: center; text-align: center; }
.academy-header { font-weight: bold; text-transform: uppercase; color: #38bdf8; }
.user-name { font-size: 3.5rem; font-family: 'Times New Roman', serif; border-bottom: 2px solid #38bdf8; display: inline-block; padding: 0 40px; margin: 20px 0; }
.role-display { font-size: 2rem; letter-spacing: 4px; color: #0f172a; }
.status { font-size: 3rem; font-weight: 900; margin: 20px 0; }
.pass { color: #22c55e; }
.fail { color: #ef4444; }
.btn-download { background: #22c55e; color: white; margin-bottom: 10px; }
.btn-retry { background: transparent; color: #94a3b8; border: 1px solid #334155; }
</style>
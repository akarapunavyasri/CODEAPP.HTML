# CODEAPP.HTML
/**
EduCode - Single-file React component (App) for a programming education platform
Features included (prototype):
- Monaco Editor integration for code editing
- Code analysis with ESLint Linter (client-side) for error detection
- Simple debugging-suggestion heuristics
- Exercise generation (randomized tasks & unit tests scaffolding)
- Interactive tutorials with step-by-step tasks and checks
- Safe execution via sandboxed iframe runner

INSTALL / RUN
1. Create a React app (Vite / Create React App / Next.js).
2. Install dependencies:
   npm install react-monaco-editor eslint @babel/parser esquery uuid
   (or yarn add ...)
3. Place this file as `EduCodeApp.jsx` and import into your app root.
4. Start the dev server.

NOTES
- This is a single-file prototype to bootstrap your product. For production, move analysis to a secure server (do not run untrusted user code server-side without sandboxing), add authentication, persistence, and expand the analysis engine with full AST-based rules and ML models.
- The code uses `eslint` Linter in-browser to produce linting messages. Some ESLint rules may require extra plugins; the example uses core rules only.
*/

import React, { useEffect, useRef, useState } from 'react'
import MonacoEditor from 'react-monaco-editor'
import { Linter } from 'eslint'
import * as babelParser from '@babel/parser'
import esquery from 'esquery'
import { v4 as uuidv4 } from 'uuid'

// ---------- Utility: sandboxed runner using iframe ----------
function createSandboxedRunner() {
  const iframe = document.createElement('iframe')
  iframe.sandbox.add('allow-scripts')
  iframe.style.display = 'none'
  document.body.appendChild(iframe)

  function run(code) {
    return new Promise((resolve) => {
      const id = 'runner-' + Math.random().toString(36).slice(2)
      window.addEventListener('message', function handler(e) {
        if (!e.data || e.data.__runnerId !== id) return
        window.removeEventListener('message', handler)
        resolve(e.data)
      })

      const wrapped = `
        (function(){
          try{
            var __result = (function(){\n${code}\n})();
            parent.postMessage({__runnerId: '${id}', success: true, result: __result}, '*')
          } catch (err) {
            parent.postMessage({__runnerId: '${id}', success: false, error: {message: err.message, stack: err.stack}}, '*')
          }
        })();
      `

      const doc = iframe.contentWindow.document
      doc.open()
      doc.write('<script>\n' + wrapped + '<\/script>')
      doc.close()
    })
  }

  function destroy() {
    document.body.removeChild(iframe)
  }

  return { run, destroy }
}

// ---------- Analysis Engine (lint + AST heuristics) ----------
function analyzeCode(source) {
  const linter = new Linter()
  // Basic ESLint config - extend as needed
  const config = {
    parserOptions: { ecmaVersion: 2020, sourceType: 'module' },
    rules: {
      'no-undef': 'error',
      'no-unused-vars': ['warn', { args: 'none' }],
      'no-console': 'off',
      'eqeqeq': 'warn',
    },
  }

  let messages = []
  try {
    messages = linter.verify(source, config)
  } catch (e) {
    messages.push({ severity: 2, message: 'Parsing error: ' + e.message })
  }

  // AST-based heuristics for debugging suggestions
  let suggestions = []
  try {
    const ast = babelParser.parse(source, { sourceType: 'module', plugins: ['jsx', 'classProperties'] })

    // Heuristic: suggest using const/let instead of var
    const varNodes = esquery(ast, 'VariableDeclarator[id.name][kind="var"]')
    if (varNodes && varNodes.length) {
      suggestions.push({
        title: 'Prefer let/const over var',
        detail: `Found ${varNodes.length} var declaration(s). var has function scoping — prefer let/const for block scoping.`,
      })
    }

    // Heuristic: detect empty catch blocks
    const emptyCatch = esquery(ast, 'CatchClause[body.body.length=0]')
    if (emptyCatch && emptyCatch.length) {
      suggestions.push({ title: 'Empty catch block', detail: 'A catch block is empty; consider logging or handling the error.' })
    }

    // Heuristic: common off-by-one loop pattern (i <= arr.length)
    const forLoops = esquery(ast, 'ForStatement')
    forLoops.forEach((f) => {
      try {
        const test = f.test && f.test.operator && f.test.right && f.test.right.value
        // crude — just push a friendly note
        suggestions.push({ title: 'Review loop bounds', detail: 'Check your for-loop test condition for off-by-one errors.' })
      } catch (e) {}
    })
  } catch (e) {
    // ignore parse failures; lint already reports them
  }

  return { messages, suggestions }
}

// ---------- Exercise Generator ----------
function generateExercise(difficulty = 'easy') {
  const id = uuidv4()
  const templates = {
    easy: [
      { prompt: 'Write a function `sum(arr)` that returns the sum of numbers in an array.', tests: [`sum([1,2,3]) === 6`, `sum([]) === 0`] },
      { prompt: 'Write a function `reverseString(s)` returning the reversed string.', tests: [`reverseString('abc') === 'cba'`, `reverseString('') === ''`] },
    ],
    medium: [
      { prompt: 'Write `unique(arr)` which returns an array of unique values (preserve order).', tests: [`JSON.stringify(unique([1,2,1])) === JSON.stringify([1,2])`] },
      { prompt: 'Implement `fibo(n)` returning n-th Fibonacci number (0-indexed).', tests: [`fibo(0)===0`, `fibo(5)===5`] },
    ],
    hard: [
      { prompt: 'Given an array of intervals, merge overlapping intervals. Implement `mergeIntervals(intervals)`.', tests: [`JSON.stringify(mergeIntervals([[1,3],[2,6]])) === JSON.stringify([[1,6]])`] },
    ],
  }

  const pool = templates[difficulty] || templates.easy
  const pick = pool[Math.floor(Math.random() * pool.length)]
  return { id, difficulty, prompt: pick.prompt, tests: pick.tests }
}

// ---------- Tutorial engine ----------
const tutorials = [
  {
    id: 'intro-1',
    title: 'Intro to Functions',
    steps: [
      { id: 's1', text: 'Write a function named `hello` that returns "Hello, world!".' , check: (src) => /function\s+hello|const\s+hello\s*=|let\s+hello\s*=/.test(src) },
      { id: 's2', text: 'Call `hello()` and ensure it returns the exact string.', check: (src) => /hello\(\)/.test(src) },
    ],
  },
]

// ---------- UI Components ----------
function AnalysisPanel({ source }) {
  const [result, setResult] = useState({ messages: [], suggestions: [] })

  useEffect(() => {
    const res = analyzeCode(source)
    setResult(res)
  }, [source])

  return (
    <div className="p-4 bg-white rounded-lg shadow-md h-full overflow-auto">
      <h3 className="text-lg font-semibold mb-2">Analysis</h3>
      <div>
        <h4 className="font-medium">Lint & Errors</h4>
        {result.messages.length === 0 ? <p>No lint errors detected.</p> : (
          <ul className="list-disc pl-5">
            {result.messages.map((m, i) => (
              <li key={i}>{m.message} {m.line ? `(line ${m.line})` : ''}</li>
            ))}
          </ul>
        )}
      </div>
      <div className="mt-3">
        <h4 className="font-medium">Suggestions</h4>
        {result.suggestions.length === 0 ? <p>No suggestions.</p> : (
          <ul className="list-disc pl-5">
            {result.suggestions.map((s, i) => (
              <li key={i}><strong>{s.title}:</strong> {s.detail}</li>
            ))}
          </ul>
        )}
      </div>
    </div>
  )
}

function ExercisePanel({ onInsert }) {
  const [difficulty, setDifficulty] = useState('easy')
  const [exercise, setExercise] = useState(null)

  function make() {
    const ex = generateExercise(difficulty)
    setExercise(ex)
  }

  return (
    <div className="p-4 bg-white rounded-lg shadow-md h-full">
      <h3 className="text-lg font-semibold mb-2">Exercises</h3>
      <div className="mb-2">
        <label className="mr-2">Difficulty</label>
        <select value={difficulty} onChange={(e) => setDifficulty(e.target.value)}>
          <option value="easy">Easy</option>
          <option value="medium">Medium</option>
          <option value="hard">Hard</option>
        </select>
        <button className="ml-3" onClick={make}>Generate</button>
      </div>
      {exercise && (
        <div>
          <h4 className="font-medium">Prompt</h4>
          <p>{exercise.prompt}</p>
          <button className="mt-2" onClick={() => onInsert(`// Exercise: ${exercise.prompt}\n// Tests: ${exercise.tests.join(' ; ')}\n\nfunction ${exercise.prompt.split(' ')[1] || 'solution'}(){\n  // your code here\n}`)}>Insert starter</button>
        </div>
      )}
    </div>
  )
}

function TutorialPanel({ onApplyCheck, source }) {
  const [current, setCurrent] = useState(tutorials[0])
  const [stepIndex, setStepIndex] = useState(0)
  const step = current.steps[stepIndex]
  const [passed, setPassed] = useState(false)

  useEffect(() => {
    if (!step) return
    try {
      const ok = step.check(source)
      setPassed(Boolean(ok))
    } catch (e) { setPassed(false) }
  }, [source, step])

  function next() {
    if (stepIndex < current.steps.length - 1) setStepIndex(stepIndex + 1)
  }

  return (
    <div className="p-4 bg-white rounded-lg shadow-md h-full">
      <h3 className="text-lg font-semibold mb-2">Tutorial: {current.title}</h3>
      <div>
        <p><strong>Step {stepIndex + 1}:</strong> {step.text}</p>
        <p className="mt-2">Status: {passed ? <span style={{color: 'green'}}>Passed</span> : <span style={{color: 'orange'}}>Incomplete</span>}</p>
        <div className="mt-2">
          <button onClick={next} disabled={!passed}>Next</button>
        </div>
      </div>
    </div>
  )
}

// ---------- Main App ----------
export default function EduCodeApp() {
  const [code, setCode] = useState('// Type your JavaScript here\nfunction sum(arr){\n  return arr.reduce((a,b)=>a+b,0)\n}\n')
  const runnerRef = useRef(null)
  const [output, setOutput] = useState(null)

  useEffect(() => {
    runnerRef.current = createSandboxedRunner()
    return () => runnerRef.current && runnerRef.current.destroy()
  }, [])

  async function run() {
    try {
      const res = await runnerRef.current.run(code)
      if (res.success) setOutput({ ok: true, result: res.result })
      else setOutput({ ok: false, error: res.error })
    } catch (e) {
      setOutput({ ok: false, error: { message: e.message } })
    }
  }

  function insertStarter(starter) {
    setCode((c) => c + '\n' + starter)
  }

  return (
    <div className="min-h-screen bg-gray-100 p-6">
      <header className="mb-6">
        <h1 className="text-2xl font-bold">EduCode — Interactive Programming Education Platform (Prototype)</h1>
        <p className="text-sm text-gray-600">Features: live analysis, suggestions, exercises, tutorials, and safe execution.</p>
      </header>

      <div className="grid grid-cols-3 gap-4">
        <div className="col-span-2">
          <div className="bg-white rounded-lg shadow-md p-2">
            <MonacoEditor
              width="100%"
              height="400"
              language="javascript"
              theme="vs-dark"
              value={code}
              options={{ selectOnLineNumbers: true, automaticLayout: true }}
              onChange={(v) => setCode(v)}
            />
            <div className="p-2 flex gap-2">
              <button onClick={run} className="px-3 py-1 rounded bg-blue-600 text-white">Run</button>
              <button onClick={() => setCode('// New scratch\n')} className="px-3 py-1 rounded border">Clear</button>
              <button onClick={() => insertStarter('// Example: log a message\nconsole.log("Hello from EduCode")')} className="px-3 py-1 rounded border">Insert Example</button>
            </div>
            <div className="p-2 bg-gray-50">
              <strong>Output:</strong>
              <pre style={{whiteSpace:'pre-wrap'}}>{output ? (output.ok ? JSON.stringify(output.result) : 'Error: ' + output.error.message) : 'No output yet.'}</pre>
            </div>
          </div>
        </div>

        <div>
          <AnalysisPanel source={code} />
        </div>

        <div className="col-span-2 grid grid-cols-2 gap-4 mt-4">
          <div>
            <ExercisePanel onInsert={insertStarter} />
          </div>
          <div>
            <TutorialPanel source={code} />
          </div>
        </div>

      </div>

    </div>
  )
}

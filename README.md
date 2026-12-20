<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Student Manager</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="page">

    <!-- Form card -->
    <section class="card">
      <h1>Student Manager</h1>

      <form id="studentForm" novalidate>
        <div class="grid">
          <div class="field">
            <label for="studentId">ID</label>
            <input type="text" id="studentId" placeholder="e.g. 0003">
          </div>

          <div class="field">
            <label for="studentName">Name</label>
            <input type="text" id="studentName" placeholder="e.g. Sok Dara">
          </div>

          <div class="field">
            <label for="studentAge">Age</label>
            <input type="number" id="studentAge" min="1" max="120" placeholder="e.g. 21">
          </div>

          <div class="field">
            <label for="studentGender">Gender</label>
            <select id="studentGender">
              <option value="">Select Gender</option>
              <option value="Male">Male</option>
              <option value="Female">Female</option>
              <option value="Other">Other</option>
            </select>
          </div>
        </div>

        <div class="actions">
          <button type="submit" id="submitBtn" class="btn btn-green">Add Student</button>
          <button type="button" id="cancelBtn" class="btn btn-light" hidden>Cancel</button>
          <button type="button" id="resetBtn" class="btn btn-light">Reset Sample Data</button>
        </div>

        <p id="message" class="message" role="status" aria-live="polite"></p>
      </form>
    </section>

    <!-- List card -->
    <section class="card">
      <div class="list-header">
        <h2>Students List (<span id="count">0</span>)</h2>
        <input type="search" id="searchInput" class="search" placeholder="Search by ID, Name, or Gender">
      </div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>ID</th>
              <th>Name</th>
              <th>Age</th>
              <th>Gender</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody id="studentTable"></tbody>
        </table>
        <p id="emptyState" class="empty" hidden>No students found.</p>
      </div>
    </section>

  </main>

  <script src="script.js"></script>
</body>
</html>
+CSS
:root {
  --bg: #f1f5f9;
  --card: #ffffff;
  --text: #1f2937;
  --muted: #6b7280;
  --line: #e5e7eb;
  --head-bg: #f8fafc;
  --green: #15803d;
  --green-dark: #166534;
  --red: #b91c1c;
  --red-dark: #991b1b;
  --radius: 10px;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif;
  font-size: 14px;
  line-height: 1.4;
}

.page {
  max-width: 780px;
  margin: 0 auto;
  padding: 24px 16px 48px;
  display: grid;
  gap: 18px;
}

.card {
  background: var(--card);
  border: 1px solid var(--line);
  border-radius: var(--radius);
  padding: 16px;
  box-shadow: 0 1px 3px rgba(15, 23, 42, 0.08);
}

h1 {
  margin: 0 0 14px;
  font-size: 22px;
}

h2 {
  margin: 0;
  font-size: 20px;
}

/* ---------- Form ---------- */
.grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 12px;
}

.field label {
  display: block;
  margin-bottom: 4px;
  font-size: 13px;
  font-weight: 600;
}

input,
select {
  width: 100%;
  padding: 9px 10px;
  border: 1px solid #d1d5db;
  border-radius: 6px;
  background: #fff;
  color: var(--text);
  font: inherit;
}

input::placeholder {
  color: #9ca3af;
}

input:focus,
select:focus {
  outline: 2px solid var(--green);
  outline-offset: 1px;
  border-color: var(--green);
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 14px;
}

.btn {
  padding: 9px 14px;
  border: 1px solid transparent;
  border-radius: 6px;
  font: inherit;
  font-weight: 700;
  font-size: 13px;
  cursor: pointer;
}

.btn-green {
  background: var(--green);
  color: #fff;
}

.btn-green:hover {
  background: var(--green-dark);
}

.btn-red {
  background: var(--red);
  color: #fff;
}

.btn-red:hover {
  background: var(--red-dark);
}

.btn-light {
  background: #fff;
  border-color: #d1d5db;
  color: var(--text);
}

.btn-light:hover {
  background: #f3f4f6;
}

.btn:focus-visible {
  outline: 2px solid #111827;
  outline-offset: 2px;
}

.message {
  min-height: 18px;
  margin: 12px 0 0;
  font-size: 13px;
  font-weight: 600;
  color: var(--green);
}

.message.error {
  color: var(--red);
}

/* ---------- List ---------- */
.list-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  flex-wrap: wrap;
  margin-bottom: 12px;
}

.search {
  width: 210px;
}

.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th,
td {
  padding: 12px 10px;
  text-align: left;
  border-bottom: 1px solid var(--line);
}

th {
  background: var(--head-bg);
  font-size: 13px;
  font-weight: 700;
}

tbody tr:hover {
  background: #fafafa;
}

td.row-actions {
  white-space: nowrap;
}

.row-actions .btn {
  padding: 5px 10px;
  font-size: 12px;
}

.empty {
  padding: 18px 10px;
  margin: 0;
  color: var(--muted);
  text-align: center;
}

/* ---------- Small screens ---------- */
@media (max-width: 520px) {
  .grid {
    grid-template-columns: 1fr;
  }

  .search {
    width: 100%;
  }
}
+JS
// ---------- Constants ----------
const STORAGE_KEY = "students";

const SAMPLE_DATA = [
  { id: "1", name: "Sok", age: 20, gender: "Male" },
  { id: "2", name: "Maly", age: 25, gender: "Female" }
];

// ---------- Elements ----------
const form = document.getElementById("studentForm");
const idInput = document.getElementById("studentId");
const nameInput = document.getElementById("studentName");
const ageInput = document.getElementById("studentAge");
const genderInput = document.getElementById("studentGender");
const submitBtn = document.getElementById("submitBtn");
const cancelBtn = document.getElementById("cancelBtn");
const resetBtn = document.getElementById("resetBtn");
const messageEl = document.getElementById("message");
const tableBody = document.getElementById("studentTable");
const countEl = document.getElementById("count");
const searchInput = document.getElementById("searchInput");
const emptyState = document.getElementById("emptyState");

// ---------- State ----------
let students = loadStudents();
let editingId = null; // ID of the student being edited, or null when adding

// ---------- Storage ----------
function loadStudents() {
  try {
    const saved = localStorage.getItem(STORAGE_KEY);
    if (saved) return JSON.parse(saved);
  } catch (error) {
    // Storage unavailable or corrupted: fall back to sample data
  }
  return SAMPLE_DATA.map((s) => ({ ...s }));
}

function saveStudents() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
  } catch (error) {
    // Ignore: the app still works for this session
  }
}

// ---------- Helpers ----------
function showMessage(text, isError = false) {
  messageEl.textContent = text;
  messageEl.classList.toggle("error", isError);
}

function escapeHtml(value) {
  return String(value)
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

function clearForm() {
  form.reset();
  editingId = null;
  idInput.disabled = false;
  submitBtn.textContent = "Add Student";
  cancelBtn.hidden = true;
}

// ---------- Render ----------
function render() {
  const keyword = searchInput.value.trim().toLowerCase();

  const visible = students.filter((s) =>
    s.id.toLowerCase().includes(keyword) ||
    s.name.toLowerCase().includes(keyword) ||
    s.gender.toLowerCase().includes(keyword)
  );

  countEl.textContent = students.length;

  tableBody.innerHTML = visible
    .map(
      (s) => `
      <tr>
        <td>${escapeHtml(s.id)}</td>
        <td>${escapeHtml(s.name)}</td>
        <td>${escapeHtml(s.age)}</td>
        <td>${escapeHtml(s.gender)}</td>
        <td class="row-actions">
          <button class="btn btn-green" data-action="edit" data-id="${escapeHtml(s.id)}">Edit</button>
          <button class="btn btn-red" data-action="delete" data-id="${escapeHtml(s.id)}">Delete</button>
        </td>
      </tr>`
    )
    .join("");

  emptyState.hidden = visible.length > 0;
}

// ---------- Add / Update ----------
form.addEventListener("submit", (event) => {
  event.preventDefault();

  const id = idInput.value.trim();
  const name = nameInput.value.trim();
  const age = Number(ageInput.value);
  const gender = genderInput.value;

  if (!id || !name || !ageInput.value || !gender) {
    showMessage("Please fill in ID, Name, Age, and Gender.", true);
    return;
  }

  if (!Number.isInteger(age) || age < 1 || age > 120) {
    showMessage("Age must be a whole number between 1 and 120.", true);
    return;
  }

  if (editingId === null) {
    // Adding a new student
    if (students.some((s) => s.id === id)) {
      showMessage(`ID "${id}" already exists. Use a different ID.`, true);
      return;
    }
    students.push({ id, name, age, gender });
    showMessage(`Added student "${name}".`);
  } else {
    // Updating an existing student
    const student = students.find((s) => s.id === editingId);
    student.name = name;
    student.age = age;
    student.gender = gender;
    showMessage(`Updated student "${name}".`);
  }

  saveStudents();
  clearForm();
  render();
});

// ---------- Edit / Delete (event delegation) ----------
tableBody.addEventListener("click", (event) => {
  const button = event.target.closest("button[data-action]");
  if (!button) return;

  const id = button.dataset.id;
  const student = students.find((s) => s.id === id);
  if (!student) return;

  if (button.dataset.action === "edit") {
    editingId = id;
    idInput.value = student.id;
    idInput.disabled = true; // ID is the unique key, so it can't change
    nameInput.value = student.name;
    ageInput.value = student.age;
    genderInput.value = student.gender;
    submitBtn.textContent = "Update Student";
    cancelBtn.hidden = false;
    nameInput.focus();
    showMessage(`Editing "${student.name}".`);
  }

  if (button.dataset.action === "delete") {
    if (!confirm(`Delete "${student.name}"?`)) return;
    students = students.filter((s) => s.id !== id);
    if (editingId === id) clearForm();
    saveStudents();
    showMessage(`Deleted student "${student.name}".`);
    render();
  }
});

// ---------- Cancel edit ----------
cancelBtn.addEventListener("click", () => {
  clearForm();
  showMessage("Edit cancelled.");
});

// ---------- Reset sample data ----------
resetBtn.addEventListener("click", () => {
  if (!confirm("Replace all students with the sample data?")) return;
  students = SAMPLE_DATA.map((s) => ({ ...s }));
  saveStudents();
  clearForm();
  searchInput.value = "";
  showMessage("Sample data restored.");
  render();
});

// ---------- Search ----------
searchInput.addEventListener("input", render);

// ---------- Start ----------
render();

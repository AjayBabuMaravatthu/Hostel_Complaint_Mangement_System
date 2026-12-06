# Source Code Snippets – HostelCare (Hostel Complaint Management System)

The full application is the single file [`index.html`](../index.html). The snippets below are taken directly from it and explain the main logic.

**Technologies:** HTML5, Tailwind CSS (CDN), JavaScript (ES6), Lucide icons, browser `localStorage`.

---

## 1. Data storage (localStorage)

All complaints are saved as a JSON array in the browser, so data remains after a page refresh.

```javascript
const STORAGE_KEY = 'hostelcare_complaints_v1';

function loadComplaints() {
    try {
        const stored = localStorage.getItem(STORAGE_KEY);
        if (stored) {
            complaints = JSON.parse(stored);
        } else {
            complaints = [...INITIAL_COMPLAINTS];
            saveComplaints();
        }
    } catch (e) {
        console.error('Error reading localStorage:', e);
        complaints = [...INITIAL_COMPLAINTS];
    }
}

function saveComplaints() {
    try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(complaints));
    } catch (e) {
        console.error('Error saving to localStorage:', e);
    }
}
```

## 2. Complaint data structure

```javascript
{
    id: 'HC-1041',
    studentName: 'Rohan Verma',
    rollNumber: '22EE1089',
    hostelBlock: 'Block A',
    roomNumber: '312',
    category: 'Wi-Fi/Internet',
    priority: 'High',            // Low | Medium | High | Urgent
    description: 'Router on the 3rd floor corridor is blinking red...',
    status: 'In Progress',       // Pending | In Progress | Resolved
    assignedStaff: 'Suresh (IT Network Tech)',
    createdAt: '2026-12-06 09:15 AM'
}
```

## 3. Lodging a new complaint (Student Portal)

```javascript
function handleComplaintSubmit(event) {
    event.preventDefault();

    const studentName = document.getElementById('studentName').value.trim();
    const rollNumber  = document.getElementById('rollNumber').value.trim().toUpperCase();
    const hostelBlock = document.getElementById('hostelBlock').value;
    const roomNumber  = document.getElementById('roomNumber').value.trim();
    const category    = document.getElementById('category').value;
    const priority    = document.getElementById('priority').value;
    const description = document.getElementById('description').value.trim();

    if (!studentName || !rollNumber || !roomNumber || !description) {
        showToast('Please fill out all required fields.', 'error');
        return;
    }

    const randomNum = Math.floor(1042 + Math.random() * 8900);
    const newTicket = {
        id: `HC-${randomNum}`,
        studentName, rollNumber, hostelBlock, roomNumber,
        category, priority, description,
        status: 'Pending',
        assignedStaff: 'Unassigned',
        createdAt: new Date().toLocaleDateString('en-CA') + ' ' +
                   new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' })
    };

    complaints.unshift(newTicket);   // newest first
    saveComplaints();
    renderComplaints();
    document.getElementById('complaint-form').reset();
    showToast(`Complaint ${newTicket.id} submitted successfully!`, 'success');
}
```

## 4. Warden actions: update status and assign technician

Assigning a technician to a **Pending** ticket automatically moves it to **In Progress**.

```javascript
function updateTicketStatus(id, newStatus) {
    const index = complaints.findIndex(c => c.id === id);
    if (index !== -1) {
        complaints[index].status = newStatus;
        saveComplaints();
        renderComplaints();
        showToast(`Ticket ${id} marked as "${newStatus}".`, 'success');
    }
}

function assignStaffMember(id, staffName) {
    const index = complaints.findIndex(c => c.id === id);
    if (index !== -1) {
        complaints[index].assignedStaff = staffName;
        if (staffName !== 'Unassigned' && complaints[index].status === 'Pending') {
            complaints[index].status = 'In Progress';
        }
        saveComplaints();
        renderComplaints();
        showToast(`Assigned ${staffName} to ${id}.`, 'info');
    }
}
```

## 5. Search and filter (Student view)

```javascript
const filtered = complaints.filter(c => {
    const matchesSearch =
        c.id.toLowerCase().includes(search) ||
        c.studentName.toLowerCase().includes(search) ||
        c.roomNumber.toLowerCase().includes(search) ||
        c.description.toLowerCase().includes(search) ||
        c.hostelBlock.toLowerCase().includes(search);
    const matchesStatus   = statusFilter === 'All'   || c.status === statusFilter;
    const matchesCategory = categoryFilter === 'All' || c.category === categoryFilter;
    return matchesSearch && matchesStatus && matchesCategory;
});
```

## 6. Dashboard counters (Warden view)

```javascript
function updateAnalytics() {
    const total    = complaints.length;
    const pending  = complaints.filter(c => c.status === 'Pending').length;
    const progress = complaints.filter(c => c.status === 'In Progress').length;
    const resolved = complaints.filter(c => c.status === 'Resolved').length;

    document.getElementById('stat-total').textContent    = total;
    document.getElementById('stat-pending').textContent  = pending;
    document.getElementById('stat-progress').textContent = progress;
    document.getElementById('stat-resolved').textContent = resolved;
}
```

## 7. Switching between Student and Warden portals

```javascript
function switchRole(role) {
    currentRole = role;
    const studentView = document.getElementById('view-student');
    const wardenView  = document.getElementById('view-warden');

    if (role === 'student') {
        studentView.classList.remove('hidden');
        wardenView.classList.add('hidden');
    } else {
        studentView.classList.add('hidden');
        wardenView.classList.remove('hidden');
    }
    renderComplaints();
}
```

## 8. Safe rendering (prevents HTML injection)

User-entered text is escaped before it is inserted into the page.

```javascript
function escapeHTML(str) {
    const div = document.createElement('div');
    div.textContent = str;
    return div.innerHTML;
}
```

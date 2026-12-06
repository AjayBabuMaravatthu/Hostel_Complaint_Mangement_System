# APIs – HostelCare (Hostel Complaint Management System)

## APIs developed
**None.** HostelCare is a client-side application (a single `index.html` file). It has no backend server and no REST API of its own. All complaint data is handled in the browser and stored with the Web Storage API (`localStorage`), under the key `hostelcare_complaints_v1`.

## APIs and services used

| API / service | Purpose in the project |
|---|---|
| Browser `localStorage` (Web Storage API) | Saves and reloads complaint tickets so data persists after refresh |
| Browser DOM API | Reads form values, renders ticket cards, shows modals and toast messages |
| Tailwind CSS CDN (`cdn.tailwindcss.com`) | Styling and responsive layout |
| Lucide Icons (`unpkg.com/lucide`) | Icons used in the interface |
| Google Fonts (Inter) | Typography |
| GitHub Pages | Free public hosting of the application |

## Functions that act as the application's internal "API"
These JavaScript functions are the operations the application exposes to its user interface:

| Function | Description |
|---|---|
| `handleComplaintSubmit(event)` | Creates a new complaint with status *Pending* |
| `updateTicketStatus(id, newStatus)` | Changes a ticket to Pending, In Progress or Resolved |
| `assignStaffMember(id, staffName)` | Assigns a technician; moves Pending tickets to In Progress |
| `promptDeleteTicket(id)` | Opens the confirmation dialog and deletes a ticket |
| `renderComplaints()` | Applies search/filters and redraws the Student or Warden view |
| `updateAnalytics()` | Updates the Total / Pending / In Progress / Resolved counters |
| `loadComplaints()` / `saveComplaints()` | Read from and write to `localStorage` |
| `resetDemoData()` | Restores the sample tickets |

## Future API plan
A later version can add a backend (for example Node.js or Django) with REST endpoints such as:
- `POST /api/complaints` – lodge a complaint
- `GET /api/complaints?status=&category=&block=` – list and filter complaints
- `PATCH /api/complaints/{id}` – update status or assigned staff
- `DELETE /api/complaints/{id}` – delete a complaint

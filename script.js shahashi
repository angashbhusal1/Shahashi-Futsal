// GitHub Pages version: static program and schedule data, no C server required.
const ACADEMY_EMAIL = 'hello@goallineacademy.example'; // Replace with your real inbox.
const programs = [
  { name: 'Little Strikers', age: 'Ages 5–8', type: 'Football', time: 'Sat & Sun · 8:00 AM', description: 'A joyful introduction to ball control, movement and teamwork.' },
  { name: 'Youth Football', age: 'Ages 9–14', type: 'Football', time: 'Tue & Thu · 4:30 PM', description: 'Build technical skill, game awareness and confidence on the pitch.' },
  { name: 'Futsal Skills', age: 'Ages 10–17', type: 'Futsal', time: 'Mon & Wed · 5:00 PM', description: 'Fast, focused sessions for close control, quick decisions and creativity.' },
  { name: 'Senior Academy', age: 'Ages 15–21', type: 'Football', time: 'Mon, Wed & Fri · 6:00 PM', description: 'Performance training, tactical learning and competitive match preparation.' }
];
const schedule = [
  { day: 'Monday', sessions: 'Futsal Skills · 5:00 PM; Senior Academy · 6:00 PM' },
  { day: 'Tuesday', sessions: 'Youth Football · 4:30 PM' },
  { day: 'Wednesday', sessions: 'Futsal Skills · 5:00 PM; Senior Academy · 6:00 PM' },
  { day: 'Thursday', sessions: 'Youth Football · 4:30 PM' },
  { day: 'Friday', sessions: 'Senior Academy · 6:00 PM' },
  { day: 'Saturday & Sunday', sessions: 'Little Strikers · 8:00 AM' }
];

const escapeHTML = value => String(value).replace(/[&<>"']/g, ch => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[ch]);
const programGrid = document.querySelector('#program-grid');
function renderPrograms(filter = 'All') {
  const items = filter === 'All' ? programs : programs.filter(item => item.type === filter);
  programGrid.innerHTML = items.map((item, index) => `
    <article class="program-card reveal">
      <span class="program-index">0${index + 1} / 0${programs.length}</span>
      <p class="program-type">${escapeHTML(item.type)} · ${escapeHTML(item.age)}</p>
      <h3>${escapeHTML(item.name)}</h3><p>${escapeHTML(item.description)}</p>
      <div class="program-meta"><span>${escapeHTML(item.time)}</span><span>Learn more ↗</span></div>
    </article>`).join('');
  observeReveals();
}
renderPrograms();
document.querySelector('#schedule-list').innerHTML = schedule.map(item => `
  <div class="schedule-row"><strong class="schedule-day">${escapeHTML(item.day)}</strong>
  <span class="schedule-sessions">${escapeHTML(item.sessions)}</span><span class="schedule-arrow">↗</span></div>`).join('');

document.querySelectorAll('.filter').forEach(button => button.addEventListener('click', () => {
  document.querySelectorAll('.filter').forEach(item => item.classList.toggle('active', item === button));
  renderPrograms(button.dataset.filter);
}));

const menuToggle = document.querySelector('.menu-toggle');
const navLinks = document.querySelector('.nav-links');
menuToggle.addEventListener('click', () => {
  const open = navLinks.classList.toggle('open');
  menuToggle.setAttribute('aria-expanded', String(open));
  menuToggle.setAttribute('aria-label', open ? 'Close navigation' : 'Open navigation');
  menuToggle.textContent = open ? '×' : '☰';
});
navLinks.querySelectorAll('a').forEach(link => link.addEventListener('click', () => {
  navLinks.classList.remove('open');
  menuToggle.setAttribute('aria-expanded', 'false');
  menuToggle.textContent = '☰';
}));

// Photo carousel: auto-advances, with accessible previous/next and dot controls.
const photos = [
  ['https://images.unsplash.com/photo-1522778119026-d647f0596c20?auto=format&fit=crop&w=1400&q=90', 'BETTER TOGETHER.'],
  ['https://images.unsplash.com/photo-1517466787929-bc90951d0974?auto=format&fit=crop&w=1400&q=90', 'MAKE YOUR MOVE.'],
  ['https://images.unsplash.com/photo-1518604666860-9ed391f76460?auto=format&fit=crop&w=1400&q=90', 'OWN THE MOMENT.']
];
const heroImage = document.querySelector('.hero-image');
const photoDots = document.querySelector('#hero-dots');
let photoIndex = 0;
let photoTimer;
function showPhoto(index) {
  photoIndex = (index + photos.length) % photos.length;
  heroImage.classList.add('changing');
  window.setTimeout(() => {
    heroImage.style.backgroundImage = `url("${photos[photoIndex][0]}")`;
    document.querySelector('#hero-label').textContent = photos[photoIndex][1];
    document.querySelector('#hero-count').textContent = `0${photoIndex + 1} / 0${photos.length}`;
    photoDots.querySelectorAll('button').forEach((dot, i) => dot.classList.toggle('active', i === photoIndex));
    heroImage.classList.remove('changing');
  }, 180);
}
photos.forEach((_, index) => {
  const button = document.createElement('button');
  button.type = 'button';
  button.setAttribute('aria-label', `Show photo ${index + 1}`);
  button.addEventListener('click', () => { showPhoto(index); restartPhotoTimer(); });
  photoDots.append(button);
});
document.querySelector('#hero-prev').addEventListener('click', () => { showPhoto(photoIndex - 1); restartPhotoTimer(); });
document.querySelector('#hero-next').addEventListener('click', () => { showPhoto(photoIndex + 1); restartPhotoTimer(); });
function restartPhotoTimer() {
  clearInterval(photoTimer);
  if (!matchMedia('(prefers-reduced-motion: reduce)').matches) photoTimer = setInterval(() => showPhoto(photoIndex + 1), 6500);
}
showPhoto(0);
restartPhotoTimer();

const testimonials = [
  ['My daughter found her confidence here. She’s made friends for life — and she can’t wait for training day.', 'PARENT OF A GOALLINE PLAYER'],
  ['The coaches make every kid feel seen. My son comes home proud of what he learned, win or lose.', 'PARENT OF A YOUTH PLAYER'],
  ['I used to be nervous about joining a team. Now futsal is the best part of my week.', 'GOALLINE FUTSAL PLAYER']
];
let quoteIndex = 0;
const quoteText = document.querySelector('#testimonial-text');
const quoteCredit = document.querySelector('#testimonial-credit');
const quoteDots = document.querySelector('#quote-dots');
function showQuote(index) {
  quoteIndex = (index + testimonials.length) % testimonials.length;
  quoteText.classList.add('fade');
  setTimeout(() => {
    quoteText.textContent = testimonials[quoteIndex][0];
    quoteCredit.textContent = `— ${testimonials[quoteIndex][1]}`;
    quoteDots.querySelectorAll('button').forEach((dot, i) => dot.classList.toggle('active', i === quoteIndex));
    quoteText.classList.remove('fade');
  }, 200);
}
testimonials.forEach((_, index) => {
  const button = document.createElement('button');
  button.type = 'button';
  button.setAttribute('aria-label', `Show testimonial ${index + 1}`);
  button.addEventListener('click', () => showQuote(index));
  quoteDots.append(button);
});
document.querySelector('#quote-prev').addEventListener('click', () => showQuote(quoteIndex - 1));
document.querySelector('#quote-next').addEventListener('click', () => showQuote(quoteIndex + 1));
showQuote(0);

// Reveal sections while scrolling and count the academy stats into view.
document.body.classList.add('js-enabled');
let revealObserver;
function observeReveals() {
  if (!('IntersectionObserver' in window)) {
    document.querySelectorAll('.reveal').forEach(el => el.classList.add('in-view'));
    return;
  }
  if (!revealObserver) revealObserver = new IntersectionObserver(entries => entries.forEach(entry => {
    if (entry.isIntersecting) { entry.target.classList.add('in-view'); revealObserver.unobserve(entry.target); }
  }), { threshold: 0.12 });
  document.querySelectorAll('.reveal:not(.in-view)').forEach(el => revealObserver.observe(el));
}
document.querySelectorAll('.section-heading,.schedule-title,.schedule-list,.story-photo,.story-copy,.coach-card,.quote-section,.join-copy,.form-card,.booking-intro,.booking-card,.faq-title,.faq-list,.contact-strip').forEach(el => el.classList.add('reveal'));
observeReveals();
if ('IntersectionObserver' in window) {
  const stats = document.querySelector('.story-stats');
  stats.querySelectorAll('strong').forEach(el => { el.dataset.goal = String(parseInt(el.textContent, 10)); });
  const counter = new IntersectionObserver(entries => entries.forEach(entry => {
    if (!entry.isIntersecting) return;
    entry.target.querySelectorAll('strong').forEach(el => {
      const goal = Number(el.dataset.goal), start = performance.now();
      function tick(now) {
        const progress = Math.min((now - start) / 900, 1);
        el.firstChild.textContent = String(Math.round(goal * (1 - Math.pow(1 - progress, 3))));
        if (progress < 1) requestAnimationFrame(tick);
      }
      requestAnimationFrame(tick);
    });
    counter.unobserve(entry.target);
  }), { threshold: 0.5 });
  counter.observe(stats);
}

// A static GitHub Pages site cannot store submissions, so open an email draft.
function emailForm(form, subject) {
  const status = form.querySelector('.form-status');
  const fields = [...new FormData(form).entries()];
  const body = fields.map(([key, value]) => `${key.replaceAll('_', ' ')}: ${value}`).join('\n');
  status.textContent = 'Opening your email app…';
  window.location.href = `mailto:${ACADEMY_EMAIL}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`;
}
document.querySelector('#registration-form').addEventListener('submit', event => {
  event.preventDefault();
  emailForm(event.currentTarget, 'Free trial request — GoalLine Academy');
});
document.querySelector('#contact-form').addEventListener('submit', event => {
  event.preventDefault();
  emailForm(event.currentTarget, 'Question — GoalLine Academy');
});

const dateField = document.querySelector('[name="preferred_date"]');
const today = new Date();
dateField.min = new Date(today.getTime() - today.getTimezoneOffset() * 60000).toISOString().slice(0, 10);
document.querySelector('#year').textContent = new Date().getFullYear();

// Futsal pitch booking demo. GitHub Pages has no shared server, so these
// pending slots are stored only in this browser; the academy confirms by email.
const bookingForm = document.querySelector('#booking-form');
const bookingDate = document.querySelector('#booking-date');
const bookingCourt = document.querySelector('#booking-court');
const bookingDuration = document.querySelector('#booking-duration');
const timeSlots = document.querySelector('#time-slots');
const bookingTime = document.querySelector('#booking-time');
const slotStatus = document.querySelector('#slot-status');
const bookingStatus = document.querySelector('#booking-status');
const bookingEmailLink = document.querySelector('#booking-email-link');
const bookingStoreKey = 'goalline-pending-pitch-requests-v1';

const localRequests = () => {
  try { return JSON.parse(localStorage.getItem(bookingStoreKey) || '[]'); }
  catch { return []; }
};
const toClock = minute => {
  const hour24 = Math.floor(minute / 60);
  const hour12 = hour24 % 12 || 12;
  return `${String(hour12).padStart(2, '0')}:${String(minute % 60).padStart(2, '0')} ${hour24 >= 12 ? 'PM' : 'AM'}`;
};
function renderTimeSlots() {
  timeSlots.replaceChildren();
  bookingTime.value = '';
  if (!bookingDate.value) { slotStatus.textContent = 'Choose a date to see available times.'; return; }
  const duration = Number(bookingDuration.value);
  const requests = localRequests();
  const now = new Date();
  const selectedDateIsToday = bookingDate.value === new Date(now.getTime() - now.getTimezoneOffset() * 60000).toISOString().slice(0, 10);
  let openCount = 0;
  for (let start = 8 * 60; start + duration <= 22 * 60; start += 60) {
    if (selectedDateIsToday && start <= now.getHours() * 60 + now.getMinutes()) continue;
    const end = start + duration;
    const unavailable = requests.some(request => request.date === bookingDate.value && request.court === bookingCourt.value && start < request.start + request.duration && end > request.start);
    const button = document.createElement('button');
    button.type = 'button';
    button.className = `time-slot${unavailable ? ' booked' : ''}`;
    button.textContent = toClock(start);
    button.disabled = unavailable;
    button.setAttribute('aria-pressed', 'false');
    button.setAttribute('aria-label', `${toClock(start)}${unavailable ? ', unavailable' : ', available'}`);
    if (!unavailable) {
      openCount++;
      button.addEventListener('click', () => {
        timeSlots.querySelectorAll('.time-slot').forEach(slot => {
          slot.classList.remove('selected');
          slot.setAttribute('aria-pressed', 'false');
        });
        button.classList.add('selected');
        button.setAttribute('aria-pressed', 'true');
        bookingTime.value = String(start);
        slotStatus.classList.remove('error');
        slotStatus.textContent = `${toClock(start)} selected · ${duration} minutes · ${bookingCourt.value}`;
      });
    }
    timeSlots.append(button);
  }
  if (!openCount) slotStatus.textContent = 'No open times left for this date. Try another day or pitch.';
  else slotStatus.textContent = 'Select an open time. Times already requested on this device are marked unavailable.';
}

const bookingToday = new Date();
const bookingTodayISO = new Date(bookingToday.getTime() - bookingToday.getTimezoneOffset() * 60000).toISOString().slice(0, 10);
bookingDate.min = bookingTodayISO;
bookingDate.value = bookingTodayISO;
function refreshBookingOptions() {
  bookingEmailLink.hidden = true;
  bookingStatus.textContent = '';
  renderTimeSlots();
}
bookingDate.addEventListener('change', refreshBookingOptions);
bookingCourt.addEventListener('change', refreshBookingOptions);
bookingDuration.addEventListener('change', refreshBookingOptions);
renderTimeSlots();

bookingForm.addEventListener('submit', event => {
  event.preventDefault();
  bookingStatus.classList.remove('error');
  if (!bookingTime.value) {
    slotStatus.classList.add('error');
    slotStatus.textContent = 'Please select an available start time first.';
    timeSlots.scrollIntoView({ behavior: 'smooth', block: 'center' });
    return;
  }
  const duration = Number(bookingDuration.value);
  const start = Number(bookingTime.value);
  const requests = localRequests();
  const collision = requests.some(request => request.date === bookingDate.value && request.court === bookingCourt.value && start < request.start + request.duration && start + duration > request.start);
  if (collision) {
    slotStatus.classList.add('error');
    slotStatus.textContent = 'That time was just requested in this browser. Please choose another slot.';
    renderTimeSlots();
    return;
  }
  const fields = Object.fromEntries(new FormData(bookingForm).entries());
  const request = { date: fields.date, court: fields.court, start, duration, reference: `GL-${Date.now().toString(36).toUpperCase()}` };
  try {
    localStorage.setItem(bookingStoreKey, JSON.stringify([...requests, request]));
  } catch {
    bookingStatus.classList.add('error');
    bookingStatus.textContent = 'Could not save this request in your browser. Please contact the academy by email.';
    return;
  }
  const body = [
    `Booking reference: ${request.reference}`,
    `Name: ${fields.name}`,
    `Phone: ${fields.phone}`,
    `Email: ${fields.email}`,
    `Pitch: ${fields.court}`,
    `Date: ${fields.date}`,
    `Start time: ${toClock(start)}`,
    `Duration: ${duration} minutes`,
    '',
    'Please confirm whether this pitch booking is available.'
  ].join('\n');
  bookingEmailLink.href = `mailto:${ACADEMY_EMAIL}?subject=${encodeURIComponent(`Pitch booking request ${request.reference}`)}&body=${encodeURIComponent(body)}`;
  bookingEmailLink.hidden = false;
  renderTimeSlots();
  bookingStatus.textContent = `Request ${request.reference} saved on this device. Send the email below to ask the academy to confirm your pitch.`;
});

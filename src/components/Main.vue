<template>
  <div class="scroll-smooth">
    <!-- Skip link for accessibility -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only bg-indigo-600 text-white px-3 py-2 fixed top-2 left-2 rounded z-50"
      >Skip to content</a
    >

    <!-- Navbar -->
    <header
      class="bg-white shadow-md fixed top-0 left-0 right-0 z-50"
      aria-label="Main navigation"
    >
      <div class="max-w-7xl mx-auto flex items-center justify-between px-4 py-3">
        <!-- Logo with Text -->
        <div class="flex items-center space-x-3">
          <img
            src=".//icons/peteruni-removebg-preview (1).png"
            alt="Peter University Logo"
            class="w-9 h-9 object-cover rounded-full"
          />
          <span class="text-lg font-semibold">Peter University</span>
        </div>

        <nav class="hidden md:flex space-x-5 text-sm" aria-label="Primary">
          <a
            v-for="item in navItems"
            :key="item.id"
            :href="`#${item.id}`"
            :class="linkClasses(item.id)"
            :aria-current="isActive(item.id) ? 'page' : null"
          >
            {{ item.label }}
          </a>
        </nav>

        <!-- Mobile toggle -->
        <div class="md:hidden">
          <button
            @click.stop="toggleMobile"
            class="p-2"
            :aria-expanded="open.toString()"
            :aria-label="open ? 'Close menu' : 'Open menu'"
            :aria-controls="'mobile-menu'"
            ref="mobileToggle"
          >
            <span v-if="!open">☰</span>
            <span v-else>✕</span>
          </button>
        </div>
      </div>

      <!-- Mobile menu -->
      <div
        v-show="open"
        id="mobile-menu"
        class="md:hidden bg-white border-t transition-all duration-200 ease-out"
        ref="mobileMenu"
        role="menu"
        aria-label="Mobile menu"
        tabindex="-1"
      >
        <div class="flex flex-col px-4 py-2 space-y-1 text-sm">
          <a
            v-for="item in navItems"
            :key="item.id + '-mobile'"
            :href="`#${item.id}`"
            @click="closeMobile"
            class="block hover:bg-gray-100 px-2 py-2 rounded transition focus:outline-offset-2"
            role="menuitem"
          >
            {{ item.label }}
          </a>
        </div>
      </div>
    </header>

    <!-- Spacer so content isn't hidden under fixed header -->
    <div class="h-16"></div>

    <!-- Sections -->
    <main id="main-content">
      <section
        v-for="item in navItems"
        :key="item.id + '-section'"
        :id="item.id"
        class="min-h-screen flex flex-col justify-center items-center px-6 text-center py-12 relative"
        :class="sectionBgClasses(item)"
      >
        <!-- Home background image + overlays -->
        <div
          v-if="item.id === 'home'"
          class="absolute inset-0"
          aria-hidden="true"
        >
          <div
            class="absolute inset-0 bg-cover bg-center"
            :style="{ backgroundImage: `url(${universityImg})` }"
          ></div>

          <!-- Optional texture / gradient overlays -->
          <div class="absolute inset-0 mix-blend-overlay opacity-50 bg-black/30"></div>
          <div class="absolute inset-0 bg-gradient-to-b from-black/30 to-black/60"></div>
        </div>

        <div class="max-w-4xl w-full space-y-8 relative z-10">
          <div>
            <h1
              class="text-4xl md:text-6xl font-bold mb-2"
              :class="item.id === 'home' ? 'text-white' : ''"
            >
              {{ item.title }}
            </h1>
            <p
              class="text-lg md:text-xl text-opacity-90 mb-6"
              :class="item.id === 'home' ? 'text-white/90' : 'text-gray-800'"
            >
              {{ item.subtitle }}
            </p>
          </div>

          <!-- Section-specific content -->
          <template v-if="item.id === 'home'">
            <div class="space-y-6">
              <p class="text-base md:text-lg text-white">
                Peter University is where passion meets purpose. Join a community committed to academic excellence,
                innovation, and holistic growth.
              </p>
              <div class="grid gap-6 md:grid-cols-3">
                <div class="p-6 bg-white/90 rounded-2xl shadow">
                  <h4 class="font-semibold mb-1">Top-ranked Programs</h4>
                  <p class="text-sm text-gray-800">Industry-aligned curricula that prepare you for tomorrow.</p>
                </div>
                <div class="p-6 bg-white/90 rounded-2xl shadow">
                  <h4 class="font-semibold mb-1">Vibrant Campus Life</h4>
                  <p class="text-sm text-gray-800">Clubs, events, and support systems that foster belonging.</p>
                </div>
                <div class="p-6 bg-white/90 rounded-2xl shadow">
                  <h4 class="font-semibold mb-1">Global Opportunities</h4>
                  <p class="text-sm text-gray-800">Exchange programs, partnerships, and research collaborations.</p>
                </div>
              </div>
              <a
                href="#admission"
                class="inline-block bg-indigo-600 text-white px-8 py-3 rounded-full font-medium hover:shadow-lg transition"
              >
                Apply Now
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'about'">
            <div class="grid gap-12 md:grid-cols-2 w-full">
              <div class="space-y-6">
                <div>
                  <h3 class="text-2xl font-semibold">Our Mission</h3>
                  <p class="text-gray-700">
                    To empower learners through transformative education grounded in integrity, innovation, and service.
                  </p>
                </div>
                <div>
                  <h3 class="text-2xl font-semibold">Our Vision</h3>
                  <p class="text-gray-700">
                    To be a leading institution shaping global citizens who drive positive change.
                  </p>
                </div>
                <div>
                  <h3 class="text-2xl font-semibold">Our History</h3>
                  <p class="text-gray-700">
                    Established in 19XX, Peter University started as a small college and has grown into a diverse academic
                    community. Our alumni serve in leadership roles around the world.
                  </p>
                </div>
              </div>
              <div class="bg-white p-6 rounded-2xl shadow space-y-4">
                <h3 class="text-2xl font-semibold">Core Values</h3>
                <div class="grid grid-cols-2 gap-3">
                  <div class="flex items-center gap-3">
                    <div class="w-3 h-3 bg-indigo-500 rounded-full"></div>
                    <span>Integrity</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="w-3 h-3 bg-green-500 rounded-full"></div>
                    <span>Excellence</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="w-3 h-3 bg-yellow-500 rounded-full"></div>
                    <span>Inclusion</span>
                  </div>
                  <div class="flex items-center gap-3">
                    <div class="w-3 h-3 bg-pink-500 rounded-full"></div>
                    <span>Innovation</span>
                  </div>
                </div>
                <div class="mt-4">
                  <a
                    href="#contact"
                    class="inline-block bg-indigo-600 text-white px-6 py-2 rounded-full font-medium hover:opacity-90 transition"
                  >
                    Learn More About Us
                  </a>
                </div>
              </div>
            </div>
          </template>

          <template v-else-if="item.id === 'academics'">
            <div class="space-y-6 w-full">
              <div class="grid gap-8 md:grid-cols-3">
                <div class="p-5 bg-white rounded-xl shadow">
                  <h4 class="font-semibold mb-1">Computer Science</h4>
                  <p class="text-sm text-gray-600">Cutting-edge software, AI, and systems training.</p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <h4 class="font-semibold mb-1">Business Administration</h4>
                  <p class="text-sm text-gray-600">Leadership, finance, and entrepreneurship education.</p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <h4 class="font-semibold mb-1">Data Analytics</h4>
                  <p class="text-sm text-gray-600">Transform data into actionable insight.</p>
                </div>
              </div>
              <p class="text-base">
                We offer undergraduate and graduate programs with small class sizes, experienced faculty, and research
                opportunities. Our curriculum is regularly updated in partnership with industry leaders.
              </p>
              <a
                href="#admission"
                class="inline-block bg-green-600 text-white px-6 py-3 rounded-full font-medium hover:shadow"
              >
                View All Programs
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'careers'">
            <div class="space-y-6 w-full">
              <p>
                Peter University’s Career Center helps students transition from campus to career with personalized
                coaching and employer connections.
              </p>
              <ul class="list-disc list-inside text-left max-w-xl mx-auto">
                <li>Resume and portfolio reviews</li>
                <li>Mock interviews & career coaching</li>
                <li>Internship placement programs</li>
                <li>Annual Career Fair with top recruiters</li>
              </ul>
              <div class="flex flex-col md:flex-row gap-6 justify-center">
                <div class="p-5 bg-white rounded-lg shadow flex-1">
                  <h5 class="font-semibold">Partner Employers</h5>
                  <p class="text-sm text-gray-600">TechCorp, Global Finance Inc., HealthPlus, InnovateX</p>
                </div>
                <div class="p-5 bg-white rounded-lg shadow flex-1">
                  <h5 class="font-semibold">Alumni Spotlight</h5>
                  <p class="text-sm text-gray-600">
                    Jane Reyes – Software Engineer at NextGen; Mark Cruz – Marketing Lead at BrandWave
                  </p>
                </div>
              </div>
              <a
                href="#contact"
                class="inline-block bg-indigo-600 text-white px-6 py-3 rounded-full font-medium hover:shadow"
              >
                Book Career Advising
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'admission'">
            <div class="space-y-6 w-full">
              <div class="grid gap-6 md:grid-cols-2">
                <div class="bg-white p-6 rounded-xl shadow">
                  <h4 class="font-semibold mb-2">How to Apply</h4>
                  <ol class="list-decimal list-inside text-left space-y-1">
                    <li>Complete the online application form.</li>
                    <li>Submit academic transcripts.</li>
                    <li>Provide recommendation letters.</li>
                    <li>Attend interview or entrance assessment (if required).</li>
                    <li>Receive decision & confirm enrollment.</li>
                  </ol>
                </div>
                <div class="bg-white p-6 rounded-xl shadow">
                  <h4 class="font-semibold mb-2">Requirements</h4>
                  <ul class="list-disc list-inside text-left space-y-1">
                    <li>High School Diploma or equivalent</li>
                    <li>Personal Statement</li>
                    <li>Recommendation Letter</li>
                    <li>Application Fee</li>
                  </ul>
                </div>
              </div>
              <div class="bg-gradient-to-r from-purple-500 to-indigo-500 text-white p-5 rounded-xl shadow">
                <h5 class="font-semibold mb-1">Scholarships Available</h5>
                <p class="text-sm">
                  Merit-based scholarships covering up to 50% of tuition. Early applicants get priority
                  consideration.
                </p>
              </div>
              <a
                href="#contact"
                class="inline-block bg-yellow-500 text-white px-8 py-3 rounded-full font-medium hover:shadow-lg transition"
              >
                Start Application
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'news'">
            <div class="space-y-6 text-left max-w-3xl mx-auto w-full">
              <div class="space-y-4">
                <div class="p-5 bg-white rounded-xl shadow">
                  <div class="flex justify-between">
                    <div>
                      <h4 class="font-semibold">Peter University Launches New Research Lab</h4>
                      <p class="text-sm text-gray-500">July 2025</p>
                    </div>
                  </div>
                  <p class="mt-2 text-gray-700">
                    The university unveiled its state-of-the-art AI and Data Innovation Lab, aimed at bridging academic
                    research with industry applications.
                  </p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <div class="flex justify-between">
                    <div>
                      <h4 class="font-semibold">Graduation Ceremony Highlights</h4>
                      <p class="text-sm text-gray-500">June 2025</p>
                    </div>
                  </div>
                  <p class="mt-2 text-gray-700">
                    Celebrating the achievements of the Class of 2025 with inspiring speeches and award recognitions.
                  </p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <div class="flex justify-between">
                    <div>
                      <h4 class="font-semibold">Scholarship Deadline Extended</h4>
                      <p class="text-sm text-gray-500">August 15, 2025</p>
                    </div>
                  </div>
                  <p class="mt-2 text-gray-700">
                    Applicants now have extra time to submit their scholarship materials. Don’t miss out!
                  </p>
                </div>
              </div>
              <a
                href="#news"
                class="inline-block bg-indigo-600 text-white px-6 py-2 rounded-full font-medium hover:shadow"
              >
                View All News
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'faqs'">
            <div class="space-y-6 max-w-2xl mx-auto text-left w-full">
              <div class="bg-white p-6 rounded-xl shadow">
                <h4 class="font-semibold mb-2">What are the admission deadlines?</h4>
                <p class="text-gray-700">Fall: September 30 | Spring: January 15</p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow">
                <h4 class="font-semibold mb-2">Is financial aid available?</h4>
                <p class="text-gray-700">
                  Yes. We offer merit-based and need-based aid. Apply through the financial aid portal during your
                  application.
                </p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow">
                <h4 class="font-semibold mb-2">Can I transfer credits?</h4>
                <p class="text-gray-700">
                  Transfer credits are evaluated individually. Submit syllabi and transcripts for review.
                </p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow">
                <h4 class="font-semibold mb-2">Is housing available?</h4>
                <p class="text-gray-700">
                  Yes, on-campus housing is limited. Early application is recommended.
                </p>
              </div>
            </div>
          </template>

          <template v-else-if="item.id === 'studentlife'">
            <div class="space-y-6 w-full">
              <p class="max-w-2xl mx-auto">
                At Peter University, student life goes beyond classrooms. Engage in clubs, events, wellness programs, and
                community service.
              </p>
              <div class="grid gap-6 md:grid-cols-3">
                <div class="p-5 bg-white rounded-xl shadow">
                  <h5 class="font-semibold">Clubs & Organizations</h5>
                  <p class="text-sm text-gray-600">Arts, Debate, Tech Guild, Environmental Society, Sports Teams</p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <h5 class="font-semibold">Signature Events</h5>
                  <p class="text-sm text-gray-600">Welcome Week, Culture Fest, Innovation Hackathon, Career Week</p>
                </div>
                <div class="p-5 bg-white rounded-xl shadow">
                  <h5 class="font-semibold">Support Services</h5>
                  <p class="text-sm text-gray-600">Counseling, Tutoring, Peer Mentorship, Health & Wellness</p>
                </div>
              </div>
              <a
                href="#contact"
                class="inline-block bg-green-600 text-white px-6 py-3 rounded-full font-medium hover:shadow"
              >
                Join a Club
              </a>
            </div>
          </template>

          <template v-else-if="item.id === 'contact'">
            <div class="max-w-2xl mx-auto space-y-6 w-full text-left">
              <p>
                Have questions or want to learn more? Reach out to our admissions or support team—happy to help.
              </p>
              <div class="grid gap-6 md:grid-cols-2">
                <div class="space-y-2">
                  <div class="flex items-center gap-2">
                    <div class="font-semibold">Email:</div>
                    <div>info@peteru.edu</div>
                  </div>
                  <div class="flex items-center gap-2">
                    <div class="font-semibold">Phone:</div>
                    <div>+63 2 1234 5678</div>
                  </div>
                  <div class="flex items-center gap-2">
                    <div class="font-semibold">Address:</div>
                    <div>123 University Ave, Metro City</div>
                  </div>
                </div>
                <form class="space-y-4">
                  <div>
                    <label class="sr-only" for="name">Your Name</label>
                    <input
                      id="name"
                      type="text"
                      placeholder="Your Name"
                      class="w-full border rounded-md px-3 py-2 focus:outline-none"
                      required
                    />
                  </div>
                  <div>
                    <label class="sr-only" for="email">Your Email</label>
                    <input
                      id="email"
                      type="email"
                      placeholder="Your Email"
                      class="w-full border rounded-md px-3 py-2 focus:outline-none"
                      required
                    />
                  </div>
                  <div>
                    <label class="sr-only" for="message">Message</label>
                    <textarea
                      id="message"
                      placeholder="Message"
                      class="w-full border rounded-md px-3 py-2 h-24 resize-none focus:outline-none"
                      required
                    ></textarea>
                  </div>
                  <button
                    type="submit"
                    class="bg-indigo-600 text-white px-6 py-2 rounded-full font-medium hover:shadow"
                  >
                    Send Message
                  </button>
                </form>
              </div>
              <div class="text-sm text-gray-500">
                Follow us on social media: Facebook · Instagram · LinkedIn
              </div>
            </div>
          </template>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-200 pt-12">
      <div class="max-w-7xl mx-auto px-6 grid grid-cols-1 md:grid-cols-4 gap-8 pb-8">
        <!-- Branding -->
        <div class="space-y-2">
          <div class="text-xl font-bold text-white">Peter University</div>
          <p class="text-sm">
            Empowering minds, inspiring futures. Connecting community through education and innovation.
          </p>
        </div>

        <!-- Quick Links -->
        <div>
          <h4 class="font-semibold mb-2">Quick Links</h4>
          <ul class="space-y-1 text-sm">
            <li><a href="#home" class="hover:underline">Home</a></li>
            <li><a href="#about" class="hover:underline">About</a></li>
            <li><a href="#academics" class="hover:underline">Academics</a></li>
            <li><a href="#admission" class="hover:underline">Admission</a></li>
          </ul>
        </div>

        <!-- Resources -->
        <div>
          <h4 class="font-semibold mb-2">Resources</h4>
          <ul class="space-y-1 text-sm">
            <li><a href="#news" class="hover:underline">News</a></li>
            <li><a href="#faqs" class="hover:underline">FAQs</a></li>
            <li><a href="#studentlife" class="hover:underline">Student Life</a></li>
            <li><a href="#contact" class="hover:underline">Contact Us</a></li>
          </ul>
        </div>

        <!-- Contact / Social -->
        <div>
          <h4 class="font-semibold mb-2">Connect</h4>
          <p class="text-sm mb-2">info@peteru.edu</p>
          <p class="text-sm mb-4">+63 2 1234 5678</p>
          <div class="flex gap-3">
            <a href="#" aria-label="Facebook" class="p-2 rounded-full bg-gray-800 hover:bg-gray-700">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path
                  d="M22 12a10 10 0 10-11.5 9.9v-7h-2v-3h2v-2.3c0-2 1.2-3.1 3-3.1.9 0 1.8.1 1.8.1v2h-1c-1 0-1.3.6-1.3 1.2V12h2.3l-.4 3h-1.9v7A10 10 0 0022 12z"
                />
              </svg>
            </a>
            <a href="#" aria-label="Instagram" class="p-2 rounded-full bg-gray-800 hover:bg-gray-700">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path
                  d="M7.75 2h8.5A5.75 5.75 0 0122 7.75v8.5A5.75 5.75 0 0116.25 22h-8.5A5.75 5.75 0 012 16.25v-8.5A5.75 5.75 0 017.75 2zm0 1.5A4.25 4.25 0 003.5 7.75v8.5A4.25 4.25 0 007.75 20.5h8.5a4.25 4.25 0 004.25-4.25v-8.5A4.25 4.25 0 0016.25 3.5h-8.5zm8.75 2a1 1 0 110 2 1 1 0 010-2zm-4.25 1.25a5.25 5.25 0 110 10.5 5.25 5.25 0 010-10.5zm0 1.5a3.75 3.75 0 100 7.5 3.75 3.75 0 000-7.5z"
                />
              </svg>
            </a>
            <a href="#" aria-label="LinkedIn" class="p-2 rounded-full bg-gray-800 hover:bg-gray-700">
              <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
                <path
                  d="M4.98 3.5a2.5 2.5 0 11-.001 5.001A2.5 2.5 0 014.98 3.5zm.02 7H2v11h3V10.5zm7.5 0h-2.9v11h2.9v-6c0-1.6.6-2.7 2-2.7 1.3 0 2.1.9 2.1 2.7v6h2.9v-6.5c0-3.5-1.8-5.1-4.2-5.1-1.9 0-2.7 1-3.2 1.8h-.1v-1.6z"
                />
              </svg>
            </a>
          </div>
        </div>
      </div>

      <div class="border-t border-gray-800">
        <div
          class="max-w-7xl mx-auto px-6 py-4 flex flex-col md:flex-row justify-between text-sm"
        >
          <div>&copy; 2025 Peter University. All rights reserved.</div>
          <div class="flex gap-4 mt-2 md:mt-0">
            <a href="#" class="hover:underline">Privacy Policy</a>
            <a href="#" class="hover:underline">Terms of Service</a>
            <a href="#" class="hover:underline">Contact</a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import universityImg from '@/assets/university.jpg' // adjust path per your build config
import { ref, onMounted, onBeforeUnmount, nextTick } from 'vue'

const open = ref(false)
const active = ref('home')
const mobileMenu = ref(null)
const mobileToggle = ref(null)

const navItems = [
  {
    id: 'home',
    label: 'Home',
    title: 'Welcome to Peter University',
    subtitle: 'Empowering minds, inspiring futures. Explore what makes us unique.',
    bg: 'image',
  },
  {
    id: 'about',
    label: 'About',
    title: 'About Peter University',
    subtitle: 'Learn our mission, history, and community impact.',
    bg: 'gray',
  },
  {
    id: 'academics',
    label: 'Academics',
    title: 'Academic Excellence',
    subtitle: 'Programs designed to challenge, support, and prepare you.',
    bg: 'white',
  },
  {
    id: 'careers',
    label: 'Careers',
    title: 'Career Opportunities',
    subtitle:
      'Paths to success start here — internships, placements, guidance.',
    bg: 'white',
  },
  {
    id: 'admission',
    label: 'Admission',
    title: 'Join Us',
    subtitle: 'Take the first step toward your future education.',
    bg: 'white',
  },
  {
    id: 'news',
    label: 'News',
    title: 'Latest News',
    subtitle: 'Stay updated with campus events and announcements.',
    bg: 'gray',
  },
  {
    id: 'faqs',
    label: 'FAQs',
    title: 'Frequently Asked Questions',
    subtitle: 'Answers to the questions students ask most.',
    bg: 'gray',
  },
  {
    id: 'studentlife',
    label: 'Student Life',
    title: 'Student Life',
    subtitle:
      'Vibrant campus, clubs, and connections beyond the classroom.',
    bg: 'white',
  },
  {
    id: 'contact',
    label: 'Contact Us',
    title: 'Get in Touch',
    subtitle: 'We’re here to help—reach out to our team.',
    bg: 'white',
  },
]

const isActive = (id) => active.value === id

const linkClasses = (id) =>
  isActive(id)
    ? 'text-indigo-600 font-semibold relative px-2 py-1 transition after:content-[""] after:block after:h-0.5 after:bg-indigo-600 after:w-full'
    : 'text-gray-700 hover:text-indigo-600 relative px-2 py-1 transition'

const sectionBgClasses = (item) => {
  if (item.id === 'home') return ''
  if (['about', 'news', 'studentlife'].includes(item.id))
    return 'bg-gray-100 text-gray-900'
  return 'bg-white text-gray-900'
}

let observer = null

const toggleMobile = async () => {
  open.value = !open.value
  if (open.value) {
    lockBodyScroll()
    await nextTick()
    const firstLink = mobileMenu.value?.querySelector('a')
    firstLink?.focus()
    mobileMenu.value?.focus()
  } else {
    closeMobile()
  }
}

const closeMobile = () => {
  if (!open.value) return
  open.value = false
  unlockBodyScroll()
  nextTick(() => {
    mobileToggle.value?.focus()
  })
}

const handleClickOutside = (e) => {
  if (
    open.value &&
    mobileMenu.value &&
    mobileToggle.value &&
    !mobileMenu.value.contains(e.target) &&
    !mobileToggle.value.contains(e.target)
  ) {
    closeMobile()
  }
}

const handleKeyDown = (e) => {
  if (e.key === 'Escape' && open.value) {
    closeMobile()
  }
  if (!open.value) return

  if (e.key === 'Tab' && mobileMenu.value) {
    const focusable = Array.from(
      mobileMenu.value.querySelectorAll(
        'a, button, [tabindex]:not([tabindex="-1"])'
      )
    ).filter((el) => !el.hasAttribute('disabled'))
    if (focusable.length === 0) return

    const first = focusable[0]
    const last = focusable[focusable.length - 1]
    if (e.shiftKey) {
      if (document.activeElement === first) {
        e.preventDefault()
        last.focus()
      }
    } else {
      if (document.activeElement === last) {
        e.preventDefault()
        first.focus()
      }
    }
  }
}

const observeSections = () => {
  const sections = navItems
    .map((i) => document.getElementById(i.id))
    .filter(Boolean)
  if (observer) observer.disconnect()
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) {
          active.value = e.target.id
        }
      })
    },
    { threshold: 0.55 }
  )
  sections.forEach((s) => observer?.observe(s))
}

const lockBodyScroll = () => {
  document.body.style.overflow = 'hidden'
}
const unlockBodyScroll = () => {
  document.body.style.overflow = ''
}

onMounted(() => {
  nextTick(() => {
    observeSections()
  })
  window.addEventListener('click', handleClickOutside)
  window.addEventListener('keydown', handleKeyDown)
})

onBeforeUnmount(() => {
  if (observer) observer.disconnect()
  window.removeEventListener('click', handleClickOutside)
  window.removeEventListener('keydown', handleKeyDown)
  unlockBodyScroll()
})
</script>

<style scoped>
html {
  scroll-behavior: smooth;
}
header a {
  position: relative;
}
/* Utility to show skip link when focused */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
  border: 0;
}
.focus\:not-sr-only:focus {
  position: static;
  width: auto;
  height: auto;
  margin: 0;
  overflow: visible;
  clip: auto;
}
</style>

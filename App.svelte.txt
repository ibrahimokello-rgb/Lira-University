<script>
  // ==============================================
  // LIRA UNIVERSITY - GROUP 3
  // FACULTY OF COMPUTER EDUCATION
  // BEAUTIFUL DESIGN - COMPETITION READY
  // ==============================================
  
  let year = 2025;
  let currentPage = $state('home');
  let demoCount = $state(0);
  
  // Courses Data
  let courses = $state([
    { id: 1, name: "Bachelor of Computer Science", code: "BCS", duration: "4 Years", fee: "1,850,000", students: 156, enrolled: false, color: "from-pink-500 to-rose-500" },
    { id: 2, name: "Bachelor of Information Technology", code: "BIT", duration: "3 Years", fee: "1,650,000", students: 142, enrolled: false, color: "from-purple-500 to-indigo-500" },
    { id: 3, name: "Diploma in Computer Science", code: "DCS", duration: "2 Years", fee: "1,250,000", students: 98, enrolled: false, color: "from-blue-500 to-cyan-500" },
    { id: 4, name: "Certificate in ICT", code: "CICT", duration: "1 Year", fee: "850,000", students: 67, enrolled: false, color: "from-green-500 to-emerald-500" },
    { id: 5, name: "Master of Computer Science", code: "MCS", duration: "2 Years", fee: "2,250,000", students: 45, enrolled: false, color: "from-orange-500 to-red-500" },
    { id: 6, name: "Postgraduate Diploma in ICT", code: "PGD", duration: "1 Year", fee: "1,950,000", students: 38, enrolled: false, color: "from-teal-500 to-green-500" }
  ]);
  
  // Faculty Data
  let faculty = [
    { name: "Prof. Dr. John Okello", title: "Dean of Faculty", expertise: "Educational Technology", icon: "👨‍🏫", color: "from-indigo-500 to-purple-500" },
    { name: "Dr. Sarah Achieng", title: "Head of Department", expertise: "Artificial Intelligence", icon: "👩‍🏫", color: "from-pink-500 to-rose-500" },
    { name: "Prof. James Ocen", title: "Professor of ICT", expertise: "Network Security", icon: "👨‍🏫", color: "from-blue-500 to-cyan-500" },
    { name: "Dr. Grace Adokorach", title: "Senior Lecturer", expertise: "Programming", icon: "👩‍🏫", color: "from-green-500 to-emerald-500" }
  ];
  
  // News Data
  let newsList = [
    { title: "🎓 10th Graduation Ceremony", date: "Dec 15, 2025", category: "Event", desc: "Celebrating 500+ graduates" },
    { title: "💻 New Computer Lab Opens", date: "Nov 10, 2025", category: "Facility", desc: "State-of-the-art equipment" },
    { title: "📢 Scholarships Available", date: "Oct 25, 2025", category: "Scholarship", desc: "Apply for government funding" },
    { title: "🤝 Microsoft Partnership", date: "Oct 15, 2025", category: "Partnership", desc: "Free certifications for students" }
  ];
  
  // Search and Filter
  let searchText = $state('');
  let showEnrolled = $state(false);
  let notification = $state('');
  let selectedCourse = $state(null);
  
  // Computed
  let filteredCourses = $derived(() => {
    let result = [...courses];
    if (showEnrolled) result = result.filter(c => c.enrolled);
    if (searchText) result = result.filter(c => 
      c.name.toLowerCase().includes(searchText.toLowerCase()) || 
      c.code.toLowerCase().includes(searchText.toLowerCase())
    );
    return result;
  });
  
  let totalStudents = $derived(() => courses.reduce((s, c) => s + c.students, 0));
  let enrolledCount = $derived(() => courses.filter(c => c.enrolled).length);
  
  // Functions
  function enrollCourse(id) {
    let course = courses.find(c => c.id === id);
    if (course && !course.enrolled) {
      course.enrolled = true;
      course.students++;
      notification = `🎉 Welcome to ${course.name}!`;
      setTimeout(() => notification = '', 3000);
    }
  }
  
  function unenrollCourse(id) {
    let course = courses.find(c => c.id === id);
    if (course && course.enrolled) {
      course.enrolled = false;
      course.students--;
      notification = `👋 Unenrolled from ${course.name}`;
      setTimeout(() => notification = '', 3000);
    }
  }
  
  function viewDetails(course) {
    selectedCourse = course;
  }
  
  function closeModal() {
    selectedCourse = null;
  }
</script>

<!-- NOTIFICATION -->
{#if notification}
  <div class="fixed top-5 right-5 z-50 bg-gradient-to-r from-green-500 to-emerald-500 text-white px-6 py-3 rounded-full shadow-2xl animate-bounce">
    {notification}
  </div>
{/if}

<!-- ===== TOP BAR ===== -->
<div class="bg-gradient-to-r from-gray-900 to-gray-800 text-white text-sm py-2">
  <div class="container mx-auto px-4 flex flex-wrap justify-between">
    <span class="flex items-center gap-1">📞 +256 123 456 789</span>
    <span class="flex items-center gap-1">✉️ info@lirauniversity.ac.ug</span>
    <span class="flex items-center gap-1">🎓 Apply Now 2025/2026</span>
  </div>
</div>

<!-- ===== HEADER ===== -->
<div class="relative bg-gradient-to-r from-indigo-700 via-purple-700 to-pink-700 text-white overflow-hidden">
  <div class="absolute inset-0 opacity-10">
    <div class="text-9xl absolute top-10 left-10">💻</div>
    <div class="text-9xl absolute bottom-10 right-10">🎓</div>
    <div class="text-8xl absolute top-1/2 left-1/3">📚</div>
  </div>
  <div class="container mx-auto px-4 py-8 relative">
    <div class="flex flex-col md:flex-row justify-between items-center">
      <div class="text-center md:text-left">
        <div class="flex items-center gap-3">
          <span class="text-6xl animate-bounce">🏛️</span>
          <div>
            <h1 class="text-5xl md:text-6xl font-bold bg-gradient-to-r from-yellow-400 to-pink-400 bg-clip-text text-transparent">Lira University</h1>
            <p class="text-xl mt-1">Faculty of Computer Education</p>
            <div class="flex gap-2 mt-2">
              <span class="bg-yellow-500 text-purple-900 px-3 py-1 rounded-full text-sm font-bold">⭐ GROUP 3 ⭐</span>
              <span class="bg-white/20 px-3 py-1 rounded-full text-sm">Svelte Framework</span>
            </div>
          </div>
        </div>
      </div>
      <div class="flex gap-4 mt-4 md:mt-0">
        <div class="bg-white/20 backdrop-blur rounded-2xl px-5 py-3 text-center">
          <div class="text-3xl font-bold">{totalStudents()}</div>
          <div class="text-xs">Students</div>
        </div>
        <div class="bg-white/20 backdrop-blur rounded-2xl px-5 py-3 text-center">
          <div class="text-3xl font-bold">{courses.length}</div>
          <div class="text-xs">Programs</div>
        </div>
        <div class="bg-white/20 backdrop-blur rounded-2xl px-5 py-3 text-center">
          <div class="text-3xl font-bold">{enrolledCount()}</div>
          <div class="text-xs">Enrolled</div>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- ===== NAVIGATION ===== -->
<nav class="bg-gradient-to-r from-indigo-800 to-purple-800 text-white sticky top-0 z-30 shadow-xl">
  <div class="container mx-auto px-4">
    <div class="flex flex-wrap justify-center gap-2 py-3">
      <button onclick={() => currentPage = 'home'} class={`px-5 py-2 rounded-full transition-all duration-300 font-semibold ${currentPage === 'home' ? 'bg-yellow-500 text-purple-900' : 'hover:bg-yellow-500/20'}`}>
        🏠 HOME
      </button>
      <button onclick={() => currentPage = 'courses'} class={`px-5 py-2 rounded-full transition-all duration-300 font-semibold ${currentPage === 'courses' ? 'bg-yellow-500 text-purple-900' : 'hover:bg-yellow-500/20'}`}>
        📚 COURSES
      </button>
      <button onclick={() => currentPage = 'faculty'} class={`px-5 py-2 rounded-full transition-all duration-300 font-semibold ${currentPage === 'faculty' ? 'bg-yellow-500 text-purple-900' : 'hover:bg-yellow-500/20'}`}>
        👨‍🏫 FACULTY
      </button>
      <button onclick={() => currentPage = 'news'} class={`px-5 py-2 rounded-full transition-all duration-300 font-semibold ${currentPage === 'news' ? 'bg-yellow-500 text-purple-900' : 'hover:bg-yellow-500/20'}`}>
        📰 NEWS
      </button>
      <button onclick={() => currentPage = 'admission'} class={`px-5 py-2 rounded-full transition-all duration-300 font-semibold ${currentPage === 'admission' ? 'bg-yellow-500 text-purple-900' : 'hover:bg-yellow-500/20'}`}>
        🎓 ADMISSION
      </button>
      <button onclick={() => demoCount++} class="bg-gradient-to-r from-yellow-400 to-orange-500 text-purple-900 px-4 py-2 rounded-full font-bold ml-2 transition transform hover:scale-105">
        ⚡ {demoCount}
      </button>
    </div>
  </div>
</nav>

<!-- ============================================ -->
<!-- HOME PAGE -->
<!-- ============================================ -->
{#if currentPage === 'home'}
  <!-- Hero -->
  <div class="bg-gradient-to-r from-indigo-600 via-purple-600 to-pink-600 text-white py-20 text-center">
    <div class="container mx-auto px-4">
      <h2 class="text-5xl font-bold mb-4 animate-pulse">Empowering Digital Educators</h2>
      <p class="text-xl mb-8">Transforming Computer Education in Uganda and Beyond</p>
      <div class="flex gap-4 justify-center flex-wrap">
        <button onclick={() => currentPage = 'admission'} class="bg-yellow-500 hover:bg-yellow-400 text-purple-900 px-8 py-3 rounded-full font-bold shadow-lg transition transform hover:scale-105">
          🎓 APPLY NOW
        </button>
        <button onclick={() => currentPage = 'courses'} class="border-2 border-white hover:bg-white hover:text-purple-800 px-8 py-3 rounded-full font-bold transition">
          📖 VIEW COURSES
        </button>
      </div>
    </div>
  </div>

  <!-- Stats -->
  <div class="py-12 bg-gray-100">
    <div class="container mx-auto px-4">
      <div class="grid md:grid-cols-4 gap-6 text-center">
        <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition transform hover:-translate-y-1">
          <div class="text-6xl mb-3">🎓</div>
          <div class="text-3xl font-bold text-purple-700">500+</div>
          <div class="text-gray-600">Graduates</div>
        </div>
        <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition transform hover:-translate-y-1">
          <div class="text-6xl mb-3">👨‍🏫</div>
          <div class="text-3xl font-bold text-purple-700">40+</div>
          <div class="text-gray-600">Faculty</div>
        </div>
        <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition transform hover:-translate-y-1">
          <div class="text-6xl mb-3">📚</div>
          <div class="text-3xl font-bold text-purple-700">15+</div>
          <div class="text-gray-600">Programs</div>
        </div>
        <div class="bg-white rounded-2xl p-6 shadow-lg hover:shadow-xl transition transform hover:-translate-y-1">
          <div class="text-6xl mb-3">🏆</div>
          <div class="text-3xl font-bold text-purple-700">10+</div>
          <div class="text-gray-600">Awards</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Featured -->
  <div class="py-12 bg-white">
    <div class="container mx-auto px-4">
      <h2 class="text-3xl font-bold text-center text-purple-800 mb-8">📚 Featured Programs</h2>
      <div class="grid md:grid-cols-3 gap-6">
        {#each courses.slice(0, 3) as course}
          <div class="bg-gradient-to-br from-gray-50 to-white rounded-2xl shadow-lg p-6 text-center hover:shadow-2xl transition">
            <div class="text-6xl mb-3">{#if course.code === "BCS"}💻{:else if course.code === "BIT"}🌐{:else}🎓{/if}</div>
            <h3 class="text-xl font-bold text-gray-800">{course.name}</h3>
            <p class="text-purple-600 text-sm">{course.duration}</p>
            <button onclick={() => { currentPage = 'courses'; viewDetails(course); }} class="mt-4 bg-gradient-to-r from-purple-600 to-pink-600 text-white px-4 py-2 rounded-full text-sm hover:scale-105 transition">
              Learn More →
            </button>
          </div>
        {/each}
      </div>
    </div>
  </div>

  <!-- Why Choose -->
  <div class="py-12 bg-gradient-to-r from-indigo-700 via-purple-700 to-pink-700 text-white">
    <div class="container mx-auto px-4 text-center">
      <h2 class="text-3xl font-bold mb-8">Why Choose Lira University?</h2>
      <div class="grid md:grid-cols-4 gap-6">
        <div><div class="text-5xl mb-2">✅</div><p class="font-bold">Accredited</p><p class="text-sm">NCHE recognized</p></div>
        <div><div class="text-5xl mb-2">💻</div><p class="font-bold">Modern Labs</p><p class="text-sm">State-of-the-art</p></div>
        <div><div class="text-5xl mb-2">👨‍🏫</div><p class="font-bold">PhD Faculty</p><p class="text-sm">Expert professors</p></div>
        <div><div class="text-5xl mb-2">💼</div><p class="font-bold">85% Employment</p><p class="text-sm">High placement</p></div>
      </div>
    </div>
  </div>
{/if}

<!-- ============================================ -->
<!-- COURSES PAGE -->
<!-- ============================================ -->
{#if currentPage === 'courses'}
  <div class="py-12 bg-gray-100">
    <div class="container mx-auto px-4">
      <div class="text-center mb-8">
        <h2 class="text-4xl font-bold text-purple-800">📚 Our Academic Programs</h2>
        <p class="text-gray-600">Choose your path to success</p>
        <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto mt-2 rounded-full"></div>
      </div>
      
      <!-- Search -->
      <div class="bg-white rounded-2xl shadow-md p-5 mb-8">
        <div class="flex flex-col md:flex-row gap-4 justify-between">
          <input type="text" bind:value={searchText} placeholder="🔍 Search courses..." class="w-full md:w-96 px-5 py-3 rounded-full border border-gray-300 focus:border-purple-500 focus:outline-none"/>
          <label class="flex items-center gap-2"><input type="checkbox" bind:checked={showEnrolled} class="w-5 h-5 text-purple-600"/> Show my enrolled courses</label>
        </div>
      </div>
      
      <!-- Courses -->
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        {#each filteredCourses() as course}
          <div class="group bg-white rounded-2xl shadow-lg overflow-hidden hover:shadow-2xl transition duration-300 transform hover:-translate-y-2">
            <div class="h-28 bg-gradient-to-r {course.color} flex items-center justify-center">
              <span class="text-6xl">{#if course.code === "BCS"}💻{:else if course.code === "BIT"}🌐{:else if course.code === "DCS"}📱{:else if course.code === "CICT"}🖥️{:else if course.code === "MCS"}🎓{:else}📚{/if}</span>
            </div>
            <div class="p-5">
              <div class="flex justify-between items-start">
                <h3 class="text-xl font-bold text-gray-800">{course.name}</h3>
                {#if course.enrolled}<span class="bg-green-100 text-green-700 text-xs px-2 py-1 rounded-full">✓ ENROLLED</span>{/if}
              </div>
              <p class="text-purple-600 font-bold text-sm">{course.code}</p>
              <div class="flex justify-between text-sm text-gray-500 mt-3"><span>🕒 {course.duration}</span><span>💰 UGX {course.fee}</span><span>👨‍🎓 {course.students}</span></div>
              <div class="flex gap-2 mt-4">
                <button onclick={() => viewDetails(course)} class="flex-1 bg-gray-100 hover:bg-gray-200 py-2 rounded-xl text-sm transition">📖 Details</button>
                {#if !course.enrolled}
                  <button onclick={() => enrollCourse(course.id)} class="flex-1 bg-gradient-to-r from-purple-600 to-pink-600 hover:from-purple-700 hover:to-pink-700 text-white py-2 rounded-xl text-sm transition">✨ Enroll</button>
                {:else}
                  <button onclick={() => unenrollCourse(course.id)} class="flex-1 bg-gradient-to-r from-red-500 to-orange-500 hover:from-red-600 hover:to-orange-600 text-white py-2 rounded-xl text-sm transition">❌ Drop</button>
                {/if}
              </div>
            </div>
          </div>
        {/each}
      </div>
    </div>
  </div>
{/if}

<!-- ============================================ -->
<!-- FACULTY PAGE -->
<!-- ============================================ -->
{#if currentPage === 'faculty'}
  <div class="py-12 bg-gradient-to-br from-gray-50 to-gray-100">
    <div class="container mx-auto px-4">
      <div class="text-center mb-8">
        <h2 class="text-4xl font-bold text-purple-800">👨‍🏫 Our Distinguished Faculty</h2>
        <p class="text-gray-600">Meet the experts shaping future computer educators</p>
        <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto mt-2 rounded-full"></div>
      </div>
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        {#each faculty as member}
          <div class="bg-white rounded-2xl shadow-lg overflow-hidden hover:shadow-2xl transition duration-300 transform hover:-translate-y-2 text-center">
            <div class="bg-gradient-to-r {member.color} p-6">
              <span class="text-7xl">{member.icon}</span>
            </div>
            <div class="p-5">
              <h3 class="font-bold text-lg text-gray-800">{member.name}</h3>
              <p class="text-purple-600 text-sm">{member.title}</p>
              <p class="text-gray-500 text-xs mt-2">🔬 {member.expertise}</p>
            </div>
          </div>
        {/each}
      </div>
      <div class="mt-10 bg-gradient-to-r from-purple-100 to-pink-100 rounded-2xl p-6 text-center">
        <p class="text-gray-700">🎓 Our faculty members are actively engaged in cutting-edge research and community development.</p>
      </div>
    </div>
  </div>
{/if}

<!-- ============================================ -->
<!-- NEWS PAGE -->
<!-- ============================================ -->
{#if currentPage === 'news'}
  <div class="py-12 bg-white">
    <div class="container mx-auto px-4">
      <div class="text-center mb-8">
        <h2 class="text-4xl font-bold text-purple-800">📰 Latest News & Events</h2>
        <p class="text-gray-600">Stay updated with university announcements</p>
        <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto mt-2 rounded-full"></div>
      </div>
      <div class="grid md:grid-cols-2 gap-6">
        {#each newsList as item}
          <div class="bg-gradient-to-br from-gray-50 to-white rounded-2xl p-6 shadow-md hover:shadow-xl transition">
            <div class="flex justify-between items-start mb-3">
              <span class="bg-gradient-to-r from-purple-100 to-pink-100 text-purple-700 text-xs px-3 py-1 rounded-full">{item.category}</span>
              <span class="text-gray-400 text-sm">{item.date}</span>
            </div>
            <h3 class="font-bold text-xl text-gray-800 mb-2">{item.title}</h3>
            <p class="text-gray-600">{item.desc}</p>
          </div>
        {/each}
      </div>
    </div>
  </div>
{/if}

<!-- ============================================ -->
<!-- ADMISSION PAGE -->
<!-- ============================================ -->
{#if currentPage === 'admission'}
  <div class="py-12 bg-gradient-to-br from-gray-50 to-gray-100">
    <div class="container mx-auto px-4">
      <div class="text-center mb-8">
        <h2 class="text-4xl font-bold text-purple-800">🎓 Admissions 2025/2026</h2>
        <p class="text-gray-600">Join Lira University - Applications are Open!</p>
        <div class="w-24 h-1 bg-gradient-to-r from-purple-500 to-pink-500 mx-auto mt-2 rounded-full"></div>
      </div>
      
      <div class="grid md:grid-cols-2 gap-8">
        <!-- Info -->
        <div class="space-y-6">
          <div class="bg-white rounded-2xl shadow-lg p-6">
            <h3 class="text-xl font-bold text-purple-800 mb-3">📋 Requirements</h3>
            <ul class="space-y-2">
              <li class="flex items-center gap-2"><span class="text-green-500">✓</span> Completed application form</li>
              <li class="flex items-center gap-2"><span class="text-green-500">✓</span> Certified academic transcripts</li>
              <li class="flex items-center gap-2"><span class="text-green-500">✓</span> Recent passport photos</li>
              <li class="flex items-center gap-2"><span class="text-green-500">✓</span> Copy of National ID</li>
              <li class="flex items-center gap-2"><span class="text-green-500">✓</span> Application fee UGX 50,000</li>
            </ul>
          </div>
          <div class="bg-gradient-to-r from-purple-600 to-pink-600 text-white rounded-2xl shadow-lg p-6">
            <h3 class="text-xl font-bold mb-3">💰 Scholarships</h3>
            <ul class="space-y-2">
              <li>🏆 Government Merit Scholarship</li>
              <li>🏆 Equity Bank Scholarship</li>
              <li>🏆 Women in Tech Scholarship</li>
              <li>🏆 District Quota Scholarship</li>
            </ul>
          </div>
        </div>
        
        <!-- Contact Form -->
        <div class="bg-white rounded-2xl shadow-lg p-6">
          <h3 class="text-2xl font-bold text-purple-800 mb-4">📝 Request Information</h3>
          <div class="space-y-4">
            <input type="text" placeholder="Full Name" class="w-full px-4 py-3 border rounded-xl focus:border-purple-500 focus:outline-none"/>
            <input type="email" placeholder="Email Address" class="w-full px-4 py-3 border rounded-xl focus:border-purple-500 focus:outline-none"/>
            <input type="tel" placeholder="Phone Number" class="w-full px-4 py-3 border rounded-xl focus:border-purple-500 focus:outline-none"/>
            <select class="w-full px-4 py-3 border rounded-xl focus:border-purple-500 focus:outline-none">
              <option>Select Program</option>
              {#each courses as course}
                <option>{course.name}</option>
              {/each}
            </select>
            <button class="w-full bg-gradient-to-r from-purple-600 to-pink-600 text-white py-3 rounded-xl font-bold hover:scale-105 transition">SUBMIT REQUEST</button>
          </div>
          <p class="text-center text-gray-500 text-sm mt-4">📞 Or call us: +256 123 456 789</p>
        </div>
      </div>
    </div>
  </div>
{/if}

<!-- ===== COURSE DETAIL MODAL ===== -->
{#if selectedCourse}
  <div class="fixed inset-0 bg-black/70 flex items-center justify-center z-50 p-4" onclick={closeModal}>
    <div class="bg-white rounded-2xl max-w-md w-full" onclick={(e) => e.stopPropagation()}>
      <div class="bg-gradient-to-r from-purple-600 to-pink-600 text-white p-5 rounded-t-2xl">
        <div class="flex justify-between items-center">
          <h3 class="text-2xl font-bold">{selectedCourse.name}</h3>
          <button onclick={closeModal} class="text-3xl hover:text-gray-200">&times;</button>
        </div>
        <p>Code: {selectedCourse.code}</p>
      </div>
      <div class="p-6">
        <p class="mb-2"><strong>📅 Duration:</strong> {selectedCourse.duration}</p>
        <p class="mb-2"><strong>💰 Fee:</strong> UGX {selectedCourse.fee}</p>
        <p class="mb-2"><strong>👨‍🎓 Students:</strong> {selectedCourse.students}</p>
        <p class="mb-4"><strong>📊 Status:</strong> {selectedCourse.enrolled ? "✓ Enrolled" : "Open"}</p>
        <div class="flex gap-3">
          {#if !selectedCourse.enrolled}
            <button onclick={() => { enrollCourse(selectedCourse.id); closeModal(); }} class="flex-1 bg-gradient-to-r from-purple-600 to-pink-600 text-white py-2 rounded-xl font-bold">ENROLL NOW</button>
          {:else}
            <button onclick={() => { unenrollCourse(selectedCourse.id); closeModal(); }} class="flex-1 bg-gradient-to-r from-red-500 to-orange-500 text-white py-2 rounded-xl font-bold">UNENROLL</button>
          {/if}
          <button onclick={closeModal} class="px-5 bg-gray-200 rounded-xl">CLOSE</button>
        </div>
      </div>
    </div>
  </div>
{/if}

<!-- ===== FOOTER ===== -->
<footer class="bg-gradient-to-r from-gray-900 to-gray-800 text-white py-8 mt-8">
  <div class="container mx-auto px-4">
    <div class="grid md:grid-cols-4 gap-6">
      <div><h3 class="font-bold text-lg">🏛️ Lira University</h3><p class="text-gray-400 text-sm">Faculty of Computer Education<br/>P.O. Box 123, Lira City, Uganda</p></div>
      <div><h4 class="font-bold mb-2">Quick Links</h4><ul class="text-gray-400 text-sm"><li>Admissions</li><li>Academic Calendar</li><li>Student Portal</li></ul></div>
      <div><h4 class="font-bold mb-2">Contact</h4><ul class="text-gray-400 text-sm"><li>📞 +256 123 456 789</li><li>✉️ info@lirauniversity.ac.ug</li></ul></div>
      <div><h4 class="font-bold mb-2">Group 3</h4><p class="text-yellow-400 font-bold">⭐ Computer Education ⭐</p><p class="text-gray-500 text-xs mt-2">Built with Svelte 5 | {year}</p></div>
    </div>
    <div class="border-t border-gray-800 mt-6 pt-6 text-center text-gray-500 text-sm">
      <p>© {year} Lira University - Faculty of Computer Education | Designed by Group 3</p>
    </div>
  </div>
</footer>

<style>
  :global(body) { margin: 0; font-family: 'Poppins', system-ui, sans-serif; background: #f9fafb; }
  @keyframes bounce { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-10px)} }
  @keyframes pulse { 0%,100%{transform:scale(1)} 50%{transform:scale(1.05)} }
  .animate-bounce { animation: bounce 0.5s ease-in-out; }
  .animate-pulse { animation: pulse 2s infinite; }
</style>
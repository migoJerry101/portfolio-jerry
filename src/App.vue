<script setup lang="ts">
import Header from './components/Header.vue'
import Pill from './components/Pill.vue';

</script>

<template>
  <Header />
  <Pill />
  <main>
    <section id="home"
      class="h-screen bg-gray-900 text-white flex flex-col items-center justify-center text-center relative ">
      <!-- Hero Text -->
      <h1 class="text-5xl md:text-6xl font-bold mb-4">
        Hi, I’m Jerry Bayoneta
      </h1>
      <p class="text-xl md:text-2xl text-gray-300 mb-6 max-w-2xl">
        I’m a <span class="text-blue-500 font-semibold">.NET Developer</span> specializing in
        building modern web applications and warehouse management solutions.
      </p>

      <!-- Call to Action Buttons -->
      <div class="flex flex-col sm:flex-row gap-4">
        <a href="#projects"
          class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-3 rounded-md text-lg font-medium transition-colors">
          View Projects
        </a>
        <a href="#contact"
          class="border border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white px-6 py-3 rounded-md text-lg font-medium transition-colors">
          Get in Touch
        </a>
      </div>

      <!-- Optional Decorative Element -->
      <div class="absolute bottom-10 animate-bounce">
        <span class="text-gray-400 text-3xl">⌄</span>
      </div>
    </section>

    <section id="about"
      class="min-h-screen bg-slate-950 text-white flex flex-col md:flex-row items-center justify-center px-6 md:px-20 py-16 gap-12">
      <!-- Left: Text content -->
      <div class="flex-1 max-w-lg">
        <h2 class="text-4xl font-bold mb-4 text-blue-500">About Me</h2>
        <p class="text-gray-300 mb-6 leading-relaxed">
          I’m <span class="font-semibold">Jerry Bayoneta</span>, a passionate <span
            class="text-blue-500 font-semibold">.NET developer</span> with around 3 years of experience
          building modern web applications and warehouse management systems. I specialize in
          <span class="font-medium">C#, ASP.NET, Entity Framework, SQL Server, and React</span>.
        </p>
        <p class="text-gray-300 mb-6 leading-relaxed">
          I enjoy working through all phases of the software development lifecycle,
          from analyzing requirements, designing, coding, testing, to deployment.
          My goal is to create efficient, maintainable, and user-friendly applications.
        </p>
        <a href="#contact"
          class="bg-blue-500 hover:bg-blue-600 text-white px-6 py-3 rounded-md text-lg font-medium transition-colors">
          Get in Touch
        </a>
      </div>

      <!-- Right: Illustration / Tech Stack -->
      <div class="flex-1 flex flex-wrap justify-center gap-4">
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">C#</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">.NET</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">ASP.NET</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">Entity Framework</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">SQL Server</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">React</div>
        <div class="bg-gray-800 px-4 py-2 rounded-full text-sm font-medium">Tailwind CSS</div>
      </div>
    </section>

    <section id="projects" class="h-screen relative pt-16 -mt-16">
    </section>

    <section id="contact" class="h-screen relative pt-16 -mt-16">
    </section>
  </main>

</template>

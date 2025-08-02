<script setup>
  import Navbar from '@/Layouts/Navbar.vue';
</script>

<template>
  <div class="min-h-screen bg-white flex justify-center">
    <div class="w-full max-w-6xl bg-white min-h-screen px-4 md:px-10 py-6 md:py-12 shadow-xl">
      <Navbar/>

      <!-- Content -->
      <div class="mb-10">
        <p class="font-bold text-sm mb-2">
         The Club’s origins date back to 1997 when the Pin High Golf and Social Club was founded on the premise of using golf to strengthen the bond between the Hellenes of Adelaide. Since its inaugural year the club has grown to have a multicultural member base where many lasting friendships have been forged.
          You do not have to be a talented golfer to join our club.  We welcome players of all abilities and have a number of team-based events during the year particularly to allow the social golfer to participate in a fun day. 
          The club as of 2011 has hosted the annual South Australian Hellenic Golf Open.  The event had unprecedented success in its inaugural year and is fast becoming one of the premier Hellenic events Australia wide.
          The club will continue to nurture and grow the event and as is undoubtedly the feature on the Hellenic Golf club calendar. 
        </p>
      </div>

      <!-- Call to action -->
      <div class="text-center my-10">
        <h2 class="text-3xl md:text-4xl font-bold mb-2">Click here to register</h2>
        <p class="mb-6 text-gray-600">Subheading that sets up context, shares more info about the website, or generally gets people psyched to keep scrolling.</p>
        <button class="bg-black text-white px-8 py-3 rounded text-lg hover:bg-gray-700">Register</button>
      </div>

      <!-- Gallery -->
      <div class="mb-10">
        <h3 class="text-2xl font-bold mb-4">Gallery</h3>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <img src="/images/show1.jpg" alt="gallery1" class="rounded-lg object-cover h-48 w-full" />
          <img src="/images/show2.jpg" alt="gallery2" class="rounded-lg object-cover h-48 w-full" />
        </div>
      </div>

      <!-- Footer -->
      <footer class="border-t pt-8 mt-10 flex flex-col md:flex-row md:items-center md:justify-between space-y-4 md:space-y-0">
        <div></div>
        <div class="text-center">
          <a class="font-bold mb-2" href="#">Contact us</a>
          <div class="flex justify-center space-x-4 text-gray-700 text-xl">
            <a href="#"><i class="fab fa-facebook"></i></a>
            <a href="#"><i class="fab fa-linkedin"></i></a>
            <a href="#"><i class="fab fa-envelope"></i></a>
            <a href="#"><i class="fab fa-instagram"></i></a>
          </div>
        </div>
      </footer>
    </div>
  </div>
</template>
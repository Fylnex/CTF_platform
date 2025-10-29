<template>
    <div
      style="height: 800px; position: relative; overflow: hidden; background-color: #060010;"
      @mousemove="handleMouseMove"
      @mouseleave="handleMouseLeave"
    >
      <LaserFlow
        :horizontalBeamOffset="0.1"
        :verticalBeamOffset="0.0"
        color="#FF79C6"
      />
  
      <div
        style="
          position: absolute;
          top: 50%;
          left: 50%;
          transform: translateX(-50%);
          width: 86%;
          height: 60%;
          background-color: #060010;
          border-radius: 20px;
          border: 2px solid #FF79C6;
          display: flex;
          align-items: center;
          justify-content: center;
          color: white;
          font-size: 2rem;
          z-index: 6;
        "
      >
        <!-- Your content here -->
        Example Box Content
      </div>
  
    </div>
  </template>
  
  <script setup>
  import { useTemplateRef } from 'vue'
  import LaserFlow from '../components/LaserFlow.vue'
  
  const revealImgRef = useTemplateRef('revealImgRef')
  
  function handleMouseMove(e) {
    const rect = e.currentTarget.getBoundingClientRect()
    const x = e.clientX - rect.left
    const y = e.clientY - rect.top
    const el = revealImgRef.value
    if (el) {
      el.style.setProperty('--mx', `${x}px`)
      el.style.setProperty('--my', `${y + rect.height * 0.5}px`)
    }
  }
  
  function handleMouseLeave() {
    const el = revealImgRef.value
    if (el) {
      el.style.setProperty('--mx', '-9999px')
      el.style.setProperty('--my', '-9999px')
    }
  }
  </script>
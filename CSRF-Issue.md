Modif de svelte.config.js

const config = {
  // ...
  kit: {
    adapter: adapter({
      out: 'build'
    }),
    csrf: {
      checkOrigin: false // TEMPORARY - remove this after testing
    }
  }
};
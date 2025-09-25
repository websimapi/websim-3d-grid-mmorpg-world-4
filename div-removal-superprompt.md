
```html
# Super Prompt: Bottom-of-Body Div Removal/Hide Logic

Implement resilient, zero-UI JavaScript that continuously detects and hides (or removes) any DIV appended to the bottom of the <body> that is not part of the app. Do not output any logs or UI. Keep the code minimal, self-contained, and safe to run on any page.

Requirements
- Scope: Only target DIV elements that become the lastElementChild of document.body.
- Behavior:
  - On load: immediately check and hide any unexpected trailing DIV.
  - Continuous: observe DOM mutations and re-check whenever nodes are added/removed.
  - Hide vs Remove: default to hiding (display: none !important). If the DIV has data-remove="true", remove it from the DOM instead.
- Safety:
  - Do not hide/remove known/allowed containers: by default, allow elements with IDs: editor-container, grid-container. (Make this list easily editable.)
  - Do not throw if document.body is not ready; defer until DOMContentLoaded.
  - Fail silently—no console logs.
  - Disconnect observer on page unload.
- Robustness:
  - Handle cases where third-party scripts re-append the DIV repeatedly; your observer must keep working.
  - If lastElementChild is not a DIV or is allowed, do nothing.
- No dependencies; plain JS only.

Acceptance Criteria
- If any external script appends a bottom-of-body DIV (e.g., ads, overlays), it is immediately hidden. If data-remove="true", it is removed.
- Allowed IDs always remain visible and untouched.
- Works both in top window and iframed environments.

Implementation (drop-in script)
```html
<script>
(function () {
  var ALLOWED_IDS = new Set(['editor-container', 'grid-container']);

  function isAllowedDiv(el) {
    if (!el || el.nodeType !== 1 || el.tagName !== 'DIV') return false;
    var id = el.id || '';
    return ALLOWED_IDS.has(id);
  }

  function hideOrRemove(div) {
    try {
      if (div.dataset && div.dataset.remove === 'true') {
        if (div.parentNode) div.parentNode.removeChild(div);
        return;
      }
      // Hide with highest priority
      div.style.setProperty('display', 'none', 'important');
      div.style.setProperty('visibility', 'hidden', 'important');
      div.style.setProperty('pointer-events', 'none', 'important');
    } catch (_) {}
  }

  function sweep() {
    try {
      var b = document.body;
      if (!b) return;
      var last = b.lastElementChild;
      if (!last) return;
      if (last.tagName === 'DIV' && !isAllowedDiv(last)) {
        hideOrRemove(last);
      }
    } catch (_) {}
  }

  function start() {
    sweep();
    var obs = new MutationObserver(function () { sweep(); });
    try {
      obs.observe(document.body, { childList: true, subtree: false });
    } catch (_) {}

    // Fallback interval in case observer misses something
    var iv = setInterval(sweep, 1000);

    function cleanup() {
      try { obs.disconnect(); } catch (_) {}
      try { clearInterval(iv); } catch (_) {}
    }
    window.addEventListener('beforeunload', cleanup, { once: true });
    window.addEventListener('pagehide', cleanup, { once: true });
  }

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', start, { once: true });
  } else {
    start();
  }
})();
</script>
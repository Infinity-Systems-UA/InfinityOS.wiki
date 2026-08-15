Creating a Window Manager (WM) for Infinity OS allows you to customize window behaviors, control geometry constraints, and adapt the shell layout for different target devices—from full desktop setups to small-screen profiles like `mobileShell`.

---

## 1. Architectural Overview & Mobile-First Principles

When building a specialized WM (e.g., for small screens or handheld displays):
* **Omit Unnecessary Controls:** For small-screen profiles, disable dragging, manual resizing, minimizing, or restoring. Hardcode full-screen geometry or stacked card layouts instead.
* **Respect Class Defaults:** Rely on standard system classes (`no-header`, `no-max`, `no-min`, `no-resize`, `no-close`, `no-move`) to prevent the default Infinity OS window frame from drawing interactive controls you don't intend to support.

---

## 2. Standardized WM Constructor & Options Matrix

Every Infinity OS Window Manager must expose a uniform class constructor taking three core arguments:

```javascript
new wm(name, icon, options)
```

### Options Object Schema (`options`)

| Property | Type | Description / Default |
| :--- | :--- | :--- |
| `url` | `string` | Remote or local URI to load inside an `<iframe>`. |
| `html` | `string` | Direct HTML string content to render inside the body. |
| `class` | `string \| Array<string>` | CSS classes applied to the window container (e.g. `'no-resize no-max'` or default class presets: `no-header`, `no-max`, `no-min`, `no-resize`, `no-close`, `no-move`). |
| `x`, `y` | `number` | Initial screen coordinates (pixels or percentage depending on WM mode). |
| `width`, `height` | `number` | Target dimensions. |
| `minWidth` / `min-width` | `number` | Minimum width constraints. |
| `maxWidth` / `max-width` | `number` | Maximum width constraints. |
| `minHeight` / `min-height` | `number` | Minimum height constraints. |
| `maxHeight` / `max-height` | `number` | Maximum height constraints. |

---

## 3. Implementing the WM Class Engine

Below is a reference baseline class implementation for Infinity OS.

```javascript
class InfinityWM {
  constructor(name, icon, options = {}) {
    this.id = 'win_' + Math.random().toString(36).substr(2, 9);
    this.name = name;
    this.icon = icon;
    this.options = Object.assign({
      url: null,
      html: '',
      class: [],
      x: 0,
      y: 0,
      width: 400,
      height: 300,
      minWidth: 200,
      maxWidth: window.innerWidth,
      minHeight: 150,
      maxHeight: window.innerHeight
    }, options);

    this.controls = new Map();
    this.state = 'normal'; // 'normal', 'maximized', 'minimized', 'closed'

    // Format classes as array
    if (typeof this.options.class === 'string') {
      this.options.class = this.options.class.split(' ');
    }

    this._initDom();
    this.oncreate?.({ id: this.id, options: this.options });
  }

  // --- Internal DOM Initialization ---
  _initDom() {
    this.element = document.createElement('div');
    this.element.id = this.id;
    this.element.className = ['io-window', ...this.options.class].join(' ');

    // Apply geometry
    this.move(this.options.x, this.options.y);
    this.resize(this.options.width, this.options.height);

    // Render payload
    if (this.options.url) {
      const iframe = document.createElement('iframe');
      iframe.src = this.options.url;
      this.element.appendChild(iframe);
    } else if (this.options.html) {
      this.element.innerHTML = this.options.html;
    }

    document.body.appendChild(this.element);
  }

  // --- Geometry & Window Controls ---
  move(x, y) {
    if (this.options.class.includes('no-move')) return;
    this.options.x = x;
    this.options.y = y;
    this.element.style.left = `${x}px`;
    this.element.style.top = `${y}px`;
  }

  resize(width, height) {
    if (this.options.class.includes('no-resize')) return;

    // Boundary validation
    const w = Math.min(Math.max(width, this.options.minWidth), this.options.maxWidth);
    const h = Math.min(Math.max(height, this.options.minHeight), this.options.maxHeight);

    this.options.width = w;
    this.options.height = h;
    this.element.style.width = `${w}px`;
    this.element.style.height = `${h}px`;

    this.onresize?.({ width: w, height: h });
  }

  // --- Window Lifecycle Methods ---
  maximize(force = false) {
    if (!force && this.options.class.includes('no-max')) return;
    this.state = 'maximized';
    this.element.classList.add('maximized');
    this.onmaximize?.();
  }

  minimize(force = false) {
    if (!force && this.options.class.includes('no-min')) return;
    this.state = 'minimized';
    this.element.classList.add('minimized');
    this.onminimize?.();
  }

  restore(force = false) {
    this.state = 'normal';
    this.element.classList.remove('maximized', 'minimized');
    this.onrestore?.();
  }

  close(force = false) {
    if (!force && this.options.class.includes('no-close')) return;
    this.onclose?.();
    this.element.remove();
    this.state = 'closed';
  }

  // --- Control Management ---
  addControl(config) {
    // config: { id, icon, label, action }
    const ctrlId = config.id || Math.random().toString(36).substr(2, 5);
    this.controls.set(ctrlId, config);
    return ctrlId;
  }

  removeControl(id) {
    return this.controls.delete(id);
  }
}
```

---

## 4. Desktop Integration: `addIcon` Implementation

To register shortcuts or launcher entries across the shell environment:

```javascript
function addIcon(name, icon, onclick) {
  const launcherContainer = document.getElementById('shell-launcher') || document.body;
  
  const iconNode = document.createElement('div');
  iconNode.className = 'wm-shortcut-icon';
  iconNode.innerHTML = `
    <img src="${icon}" alt="${name}" />
    <span>${name}</span>
  `;
  
  iconNode.addEventListener('click', (e) => {
    onclick(e);
  });

  launcherContainer.appendChild(iconNode);
  return iconNode;
}
```

---

## 5. Global Binding & Autoload Rules

> ⚠️ **Important:** Do not re-declare `wm` using `let`, `var`, or `const`. Re-declaring `wm` breaks scope isolation and breaks window manager swapping on global hot-reloads.

Assign the new class directly to the global variable:

```javascript
// ✅ CORRECT: Reassign the global window manager handle
wm = InfinityWM;

// ❌ INCORRECT:
// let wm = InfinityWM; 
// const wm = class ...
```

### Automatic Autoload
Since the May update of Infinity Store, JS packages automatically bind to autoload upon installation.

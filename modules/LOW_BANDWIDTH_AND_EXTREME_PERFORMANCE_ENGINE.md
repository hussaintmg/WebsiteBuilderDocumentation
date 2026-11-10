# Module Specification: Extreme Low-Bandwidth & Slow Network Performance Optimization Engine

> **PURPOSE**: Provides optional techniques for improving user experience on slow networks and constrained devices. Select them after identifying the users, workload, network profile, browser support, privacy needs, and operational cost. The code, byte counts, savings, latency, and quality figures in this document are illustrative examples, not guaranteed results or universal budgets. Measure the target deployment before adopting a budget or architecture.

---

## 🏛️ 1. The Core Challenge: Slow Networks & High-Latency Devices

In developing regions and mobile environments, users frequently experience:
- **High Round-Trip Time (RTT)**: 400ms – 1,500ms latency per request. Every redundant HTTP hop multiplies load times.
- **Packet Loss & Throttled Bandwidth**: Effective speeds often drop below `50 – 250 kbps` (2G / slow 3G).
- **CPU & Memory Bottlenecks**: Budget smartphones struggle with parsing multi-megabyte JavaScript bundles, causing browser freezes.
- **The Data Panic**: Customers on limited mobile data packages hesitate to open websites with auto-playing videos and uncompressed multi-megabyte images.

```
┌────────────────────────────────────────────────────────────────────────┐
│               THE 5 PILLARS OF EXTREME LOW-BANDWIDTH SPEED             │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Adaptive Images and Placeholders (choose formats and LQIP as useful)  │
│ 2. Server Rendering/Streaming and Purposeful Data Selection             │
│ 3. Offline/Cache Behavior when Product Semantics Allow It                │
│ 4. Measured JavaScript, Font, Image, and Media Budgets                   │
│ 5. Graceful Auto-Degradation & Manual "Data Saver" UI Toggle           │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 📶 2. Pillar 1: Network Quality Detection & Adaptive Downgrade

Detects the user's connection speed using the browser's Network Information API and automatically adjusts visual assets.

### 2.1 The `useNetworkQuality.ts` Hook

```typescript
// hooks/useNetworkQuality.ts
"use client";

import { useState, useEffect } from "react";

export type EffectiveConnectionType = "slow-2g" | "2g" | "3g" | "4g";

export interface NetworkQualityState {
  effectiveType: EffectiveConnectionType;
  saveData: boolean;
  rtt: number;           // Round-trip time in milliseconds
  downlink: number;      // Bandwidth estimate in Mbps
  isLowBandwidth: boolean; // True if on 2G, slow-3G, or Save-Data is active
  manualDataSaver: boolean;
  toggleManualDataSaver: () => void;
}

export function useNetworkQuality(): NetworkQualityState {
  const [effectiveType, setEffectiveType] = useState<EffectiveConnectionType>("4g");
  const [saveData, setSaveData] = useState<boolean>(false);
  const [rtt, setRtt] = useState<number>(50);
  const [downlink, setDownlink] = useState<number>(10);
  const [manualDataSaver, setManualDataSaver] = useState<boolean>(() => {
    if (typeof window !== "undefined") {
      return localStorage.getItem("app_data_saver") === "true";
    }
    return false;
  });

  useEffect(() => {
    if (typeof window === "undefined" || !("connection" in navigator)) return;

    const conn = (navigator as any).connection;

    const updateConnectionStatus = () => {
      setEffectiveType(conn.effectiveType || "4g");
      setSaveData(Boolean(conn.saveData));
      setRtt(conn.rtt || 50);
      setDownlink(conn.downlink || 10);
    };

    updateConnectionStatus();
    conn.addEventListener("change", updateConnectionStatus);

    return () => conn.removeEventListener("change", updateConnectionStatus);
  }, []);

  const toggleManualDataSaver = () => {
    const nextVal = !manualDataSaver;
    setManualDataSaver(nextVal);
    localStorage.setItem("app_data_saver", String(nextVal));
  };

  const isLowBandwidth =
    manualDataSaver ||
    saveData ||
    effectiveType === "slow-2g" ||
    effectiveType === "2g" ||
    (effectiveType === "3g" && rtt > 600);

  return {
    effectiveType,
    saveData,
    rtt,
    downlink,
    isLowBandwidth,
    manualDataSaver,
    toggleManualDataSaver,
  };
}
```

### 2.2 Manual "Data Saver" UI Header Pill (`DataSaverPill.tsx`)

Renders a sleek, unobtrusive toggle in the header or mobile footer drawer:

```tsx
// components/performance/DataSaverPill.tsx
"use client";

import React from "react";
import { useNetworkQuality } from "@/hooks/useNetworkQuality";
import { Zap, ShieldCheck } from "lucide-react";

export function DataSaverPill() {
  const { isLowBandwidth, manualDataSaver, toggleManualDataSaver, effectiveType } = useNetworkQuality();

  return (
    <button
      onClick={toggleManualDataSaver}
      title={`Network: ${effectiveType.toUpperCase()} | Click to toggle Data Saver`}
      className={`inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full text-xs font-medium transition-all ${
        isLowBandwidth
          ? "bg-amber-500/15 text-amber-600 dark:text-amber-400 border border-amber-500/30"
          : "bg-zinc-100 dark:bg-zinc-800 text-zinc-600 dark:text-zinc-300 hover:bg-zinc-200"
      }`}
    >
      {isLowBandwidth ? (
        <>
          <Zap className="w-3.5 h-3.5 fill-current animate-pulse text-amber-500" />
          <span>Data Saver ON</span>
        </>
      ) : (
        <>
          <ShieldCheck className="w-3.5 h-3.5" />
          <span>Standard Mode</span>
        </>
      )}
    </button>
  );
}
```

---

## 🖼️ 3. Pillar 2: Adaptive Image Pipeline & BlurHash Placeholders

### 3.1 Automatic Upload Transcoding & BlurHash Generation
When image uploads and a server-side media pipeline are in scope, the server can create appropriate responsive formats and placeholders. Conversion formats, quality, storage, and size savings depend on the source media and target devices; measure before and after for the actual library and content.

```typescript
// lib/media/imageOptimizer.ts
import sharp from "sharp";
import { encode } from "blurhash";

export interface OptimizedImageResult {
  optimizedBuffer: Buffer;
  mimeType: "image/webp" | "image/avif";
  width: number;
  height: number;
  sizeBytes: number;
  blurHash: string;
}

export async function optimizeUploadedImage(
  inputBuffer: Buffer,
  options: { maxWidth?: number; format?: "webp" | "avif"; quality?: number } = {}
): Promise<OptimizedImageResult> {
  const maxWidth = options.maxWidth || 1920;
  const quality = options.quality || 80;

  // 1. Resize & transcode to WebP
  let pipeline = sharp(inputBuffer).rotate(); // auto-orient based on EXIF
  const metadata = await pipeline.metadata();

  if (metadata.width && metadata.width > maxWidth) {
    pipeline = pipeline.resize({ width: maxWidth, withoutEnlargement: true });
  }

  const optimizedBuffer = await pipeline
    .webp({ quality, effort: 4 })
    .toBuffer();

  const finalMeta = await sharp(optimizedBuffer).metadata();

  // 2. Generate ultra-compact BlurHash (32x32 raw pixel sample)
  const rawPixelData = await sharp(optimizedBuffer)
    .resize(32, 32, { fit: "inside" })
    .ensureAlpha()
    .raw()
    .toBuffer({ resolveWithObject: true });

  const blurHash = encode(
    new Uint8ClampedArray(rawPixelData.data),
    rawPixelData.info.width,
    rawPixelData.info.height,
    4,
    3
  );

  return {
    optimizedBuffer,
    mimeType: "image/webp",
    width: finalMeta.width || 0,
    height: finalMeta.height || 0,
    sizeBytes: optimizedBuffer.length,
    blurHash,
  };
}
```

### 3.2 Adaptive Image Component (`<AdaptiveImage />`)
On slow connections (`isLowBandwidth === true`), automatically requests lower dimensions and displays the BlurHash LQIP instantly.

```tsx
// components/media/AdaptiveImage.tsx
"use client";

import React, { useState } from "react";
import Image from "next/image";
import { useNetworkQuality } from "@/hooks/useNetworkQuality";
import { resolveMediaUrl, MediaInput } from "@/lib/storage/resolveMediaUrl";

interface Props {
  asset: MediaInput;
  alt: string;
  width: number;
  height: number;
  className?: string;
  priority?: boolean;
}

export function AdaptiveImage({ asset, alt, width, height, className = "", priority = false }: Props) {
  const { isLowBandwidth } = useNetworkQuality();
  const [isLoaded, setIsLoaded] = useState(false);

  // If slow network, request 50% smaller resolution and 60% quality from image CDN
  const targetWidth = isLowBandwidth ? Math.round(width * 0.6) : width;
  const targetQuality = isLowBandwidth ? 55 : 80;

  const src = resolveMediaUrl(asset, { width: targetWidth, quality: targetQuality });
  const blurDataURL = typeof asset === "object" && asset?.blurHash 
    ? `data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4IDUiPjxyZWN0IHdpZHRoPSI4IiBoZWlnaHQ9IjUiIGZpbGw9IiNlNWU3ZWIiLz48L3N2Zz4=`
    : undefined;

  return (
    <div className={`relative overflow-hidden bg-zinc-100 dark:bg-zinc-800 ${className}`}>
      <Image
        src={src}
        alt={alt}
        width={width}
        height={height}
        priority={priority && !isLowBandwidth} // Disable priority preloading on slow 2G
        loading={priority && !isLowBandwidth ? "eager" : "lazy"}
        placeholder={blurDataURL ? "blur" : "empty"}
        blurDataURL={blurDataURL}
        onLoad={() => setIsLoaded(true)}
        className={`w-full h-full object-cover transition-opacity duration-300 ${
          isLoaded ? "opacity-100" : "opacity-0"
        }`}
      />
    </div>
  );
}
```

---

## ⚡ 4. Pillar 3: Streaming SSR & MongoDB Projection Pruning

### 4.1 Select Only Data Needed by the Operation
For listing endpoints, select fields needed by the response and its business rules. Avoid transferring large unrelated fields when they are not needed, but include data required for authorization, filtering, sorting, and correct behavior. The size reduction depends on the actual records and projection.

```typescript
// lib/products/getProducts.ts
import { db } from "@/lib/db";

export async function getLightweightProductList(tenantId: string, page = 1, limit = 20) {
  const skip = (page - 1) * limit;

  // Select fields needed for the response and its behavior.
  const products = await db.product.findMany({
    where: { tenantId, status: "PUBLISHED" },
    select: {
      id: true,
      title: true,
      slug: true,
      price: true,
      salePrice: true,
      category: true,
      featuredImage: {
        select: {
          url: true,
          blurHash: true,
          dimensions: true,
        },
      },
      // Large unrelated fields can be fetched separately when needed.
    },
    skip,
    take: limit,
  });

  return products;
}
```

### 4.2 React Server Component (RSC) Streaming with `<Suspense>`
With a suitable server-rendering setup, a Suspense boundary can let the server send shell and fallback content while slower data work continues. Actual response and rendering times depend on the application, network, cache state, and backend; measure them against the product's targets.

```tsx
// app/products/page.tsx
import { Suspense } from "react";
import { ProductGridSkeleton } from "@/components/products/ProductGridSkeleton";
import { ProductListStreamer } from "@/components/products/ProductListStreamer";

export const dynamic = "force-dynamic";

export default function ProductsPage() {
  return (
    <main className="max-w-7xl mx-auto px-4 py-8">
      {/* The shell can render while the data section is pending. */}
      <div className="mb-6">
        <h1 className="text-3xl font-extrabold tracking-tight">Our Catalog</h1>
        <p className="text-sm text-zinc-500">Fast, streamlined shopping</p>
      </div>

      {/* ⚡ Suspense boundary streams data asynchronously */}
      <Suspense fallback={<ProductGridSkeleton count={8} />}>
        <ProductListStreamer />
      </Suspense>
    </main>
  );
}
```

---

## 💾 5. Pillar 4: Optional Persistent Cache (IndexedDB)

For data whose freshness and privacy rules allow it, a persistent cache can reuse a valid local response and optionally revalidate it. It does not guarantee offline availability or eliminate all network requests; define expiration, invalidation, tenant/user isolation, and stale-data behavior before enabling it.

```typescript
// lib/cache/offlineSwrStorage.ts
import { State } from "swr";

const DB_NAME = "app_offline_cache";
const STORE_NAME = "swr_store";

function getDB(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    if (typeof window === "undefined") return;
    const req = indexedDB.open(DB_NAME, 1);
    req.onupgradeneeded = () => req.result.createObjectStore(STORE_NAME);
    req.onsuccess = () => resolve(req.result);
    req.onerror = () => reject(req.error);
  });
}

export const offlineSwrStorage = {
  getItem: async (key: string): Promise<State<any> | undefined> => {
    try {
      const db = await getDB();
      return new Promise((resolve) => {
        const tx = db.transaction(STORE_NAME, "readonly");
        const req = tx.objectStore(STORE_NAME).get(key);
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => resolve(undefined);
      });
    } catch {
      return undefined;
    }
  },
  setItem: async (key: string, value: State<any>): Promise<void> => {
    try {
      const db = await getDB();
      const tx = db.transaction(STORE_NAME, "readwrite");
      tx.objectStore(STORE_NAME).put(value, key);
    } catch (e) {
      console.warn("[Offline Cache] Write failed:", e);
    }
  },
  removeItem: async (key: string): Promise<void> => {
    try {
      const db = await getDB();
      const tx = db.transaction(STORE_NAME, "readwrite");
      tx.objectStore(STORE_NAME).delete(key);
    } catch {}
  },
};
```

---

## 📦 6. Optional JavaScript and Font Budgets

Use bundle analysis and field data to set a budget that fits the product, framework, feature set, and supported devices. The historical values and savings in this section are examples only. Do not remove user-needed functionality or locale/glyph coverage just to hit a generic byte limit.

### 6.1 Font Subsetting & `font-display: swap`
Default Google Web Fonts contain 1,000+ glyphs (Cyrillic, Greek, Vietnamese) totaling 300KB+. We subset the font to basic Latin (English/Urdu numerals) dropping font size to **22KB**.

```css
/* styles/fonts.css */
@font-face {
  font-family: 'Plus Jakarta Sans';
  font-style: normal;
  font-weight: 400 700;
  font-display: swap; /* 🚀 Zero Flash of Invisible Text (FOIT) */
  src: url('/fonts/plus-jakarta-sans-latin-subset.woff2') format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02BB-02BC, U+02C6, U+02DA, U+02DC, U+2000-206F;
}
```

### 6.2 Route-Level Heavy Library Code-Splitting (`next/dynamic`)
Never bundle Three.js, Monaco Editor, Chart.js, or Canvas animation libraries in the main root layout.

```typescript
// components/analytics/RevenueChartLazy.tsx
import dynamic from "next/dynamic";

export const RevenueChartLazy = dynamic(
  () => import("./RevenueChart").then((mod) => mod.RevenueChart),
  {
    ssr: false,
    loading: () => <div className="h-64 rounded-xl bg-zinc-100 dark:bg-zinc-800 animate-pulse" />,
  }
);
```

---

## 🚀 7. Optional Adaptive Delivery Examples

The savings shown below are illustrative scenario values, not expected or guaranteed results. Confirm content quality, accessibility, data-saving behavior, and user choice against the real implementation.

| Component / Feature | High-Speed 4G/WiFi Mode | Low-Bandwidth / 2G / Data Saver Mode | Bandwidth Savings |
| :--- | :--- | :--- | :--- |
| **Hero Background Video** | Autoplays 1080p WebM loop | Disables video; displays static 25KB WebP poster | **-98% (5MB ➔ 25KB)** |
| **3D Three.js Model Viewer** | Interactive WebGL canvas | Displays high-res 2D preview snapshot with "Tap to load 3D" | **-90% (8MB ➔ 80KB)** |
| **Catalog Product Images** | 80% Quality AVIF (1200px) | 55% Quality WebP (600px) + instant BlurHash LQIP | **-75% (200KB ➔ 45KB)** |
| **Next.js Link Prefetching** | Full prefetch on hover | Prefetching disabled (`prefetch={false}`) | **-80% wasted network requests** |
| **Database Listing Queries** | Standard JSON | Strict projection pruning (removes heavy audit/reviews) | **-88% (400KB ➔ 48KB)** |
| **Repeated Page Views** | Fresh network round-trip | Show a valid local cached response while refreshing when product semantics allow it | Measure transfer and staleness |

---

## 🛡️ 8. Verification and Product-Specific Performance Budgets

- [ ] **Choose relevant user-experience metrics**: For web pages, use current field/lab measurement guidance for LCP, INP, and CLS; segment data appropriately and set product acceptance goals. These are not local API response-time targets.
- [ ] **Choose a bundle/media budget from the actual feature set and supported devices**; document how the budget is measured and reviewed.
- [ ] **Verify stable layout and loading states** for the media used by this product; placeholders and skeletons are optional implementation choices.
- [ ] **Use data-saving or degraded modes only when useful and predictable**, with clear user controls where appropriate.
- [ ] **Enable transport compression through the selected platform where supported** and confirm it does not break caching, streaming, or content negotiation.

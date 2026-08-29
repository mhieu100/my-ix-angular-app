# Architecture & Tech Stack Guidelines (Siemens S7 Web API & Angular 17+ Standalone with Siemens iX)

This document defines the technical standards, project structure, and mandatory constraints for developing monitoring and control applications communicating with Siemens S7-1200 / S7-1500 PLCs via the SIMATIC S7 Web Server JSON-RPC 2.0 API.

---

## 1. Approved Tech Stack

| Component | Technology / Library | Purpose & Requirements |
| :--- | :--- | :--- |
| **Framework** | **Angular v17+ / Standalone Architecture** | Eliminates `NgModule` in favor of standalone components, directives, and pipes to optimize bundle size, lazy loading, and tree-shaking. |
| **PLC Communication** | `@siemens/simatic-s7-webserver-api` | Official Siemens SDK for Web API interaction over JSON-RPC 2.0 via HTTPS. |
| **UI Design System** | **Siemens iX (`@siemens/ix-angular`)** | Official Siemens Industrial Experience design system for HMI/SCADA layouts, industrial widgets, dark/light themes, and accessibility. |
| **Industrial Charts & Grids** | `@siemens/ix-echarts` & `@siemens/ix-aggrid` | Industrial data visualization and high-performance tabular data using Siemens iX themes. |
| **Reactivity & State** | **Angular Signals + RxJS** | Manages reactive state using Angular Signals (`signal`, `computed`, `toSignal`) and handles real-time PLC tag data polling with RxJS operators. |
| **Build Tooling** | `@angular/build:application` | Modern esbuild/Vite-based application builder with browser polyfills configured in `angular.json`. |
| **Type Safety** | **TypeScript (Strict Mode)** | Enforces strict typing for JSON-RPC payloads, authentication tokens, and PLC data types. |

---

## 2. Banned Technologies & Anti-Patterns

- ❌ **Prohibited AWP Commands (Automated Web Page):** Do not use legacy template-based HTML variable commands (`<!-- AWP_In_Variable ... -->`). All communication must use the JSON-RPC 2.0 Web API (`PlcProgram.Read`, `PlcProgram.Write`, `Api.Batch`).
- ❌ **Prohibited Single-Tag High Frequency Polling:** Do not execute separate HTTP requests for individual PLC tags. High-frequency individual requests overwhelm the PLC's limited web server worker threads. Always batch requests using multi-tag reads or `Api.Batch`.
- ❌ **Prohibited Unauthenticated / Raw HTTP Calls:** Do not make raw `fetch()` calls bypassing authentication token headers. All communication must route through the configured Siemens SDK client or authenticated HTTP interceptors with `X-Auth-Token`.
- ❌ **Prohibited Memory Leaks:** Never leave active RxJS subscriptions open on polling intervals. Subscriptions must be declared with `toSignal()` or cleaned up using `takeUntilDestroyed()`.
- ❌ **Prohibited Unencrypted HTTP:** All PLC Web Server traffic must use `HTTPS` (port 443 / SSL/TLS).
- ❌ **Prohibited Hardcoded Credentials:** Never store PLC administrative usernames or passwords in client-side code or repositories.

---

## 3. Project Directory Architecture

```text
src/
├── app/
│   ├── core/                          # [Singleton] Core application infrastructure
│   │   ├── config/                    # Environment settings and PLC endpoints
│   │   ├── guards/                    # Auth and route protection guards
│   │   ├── interceptors/              # HTTPS headers & X-Auth-Token interceptors
│   │   ├── models/                    # Data models, PLC Tag types, and DTOs
│   │   └── services/                  # Singleton communication & state services
│   │       ├── auth.service.ts        # Siemens Web API session & Keep-Alive loop
│   │       └── plc-data.service.ts    # Siemens SDK wrapper (Batch Read/Write operations)
│   ├── features/                      # [Standalone Components] Domain feature modules
│   │   ├── overview-tank/             # Tank level monitoring & control
│   │   │   ├── overview-tank.component.ts
│   │   │   ├── overview-tank.component.html
│   │   │   └── overview-tank.component.scss
│   │   ├── data-view/                 # Real-time tag data tables & trend charts
│   │   └── alarms/                    # Diagnostic alarms & PLC event logs
│   ├── shared/                        # [Shared Widgets] Reusable UI components
│   │   ├── components/                # Industrial UI widgets (Pumps, Valves, Gauges)
│   │   ├── pipes/                     # Engineering unit formatters (bar, °C, m³, %)
│   │   └── directives/                # Reusable UI behavior directives
│   ├── app.component.ts               # Root Standalone Component (with IxApplication)
│   ├── app.config.ts                  # Application configuration & providers
│   └── app.routes.ts                  # Application routing definitions
├── styles.css                         # Siemens iX base stylesheets
└── angular.json                       # Angular workspace & builder configuration
```

---

## 4. Web API Integration Rules & Code Examples

### 4.1. Browser Polyfills Configuration (`angular.json`)

When using `@siemens/simatic-s7-webserver-api` with modern `@angular/build:application`, configure any required Node.js browser polyfills in `angular.json`:

```json
"architect": {
  "build": {
    "builder": "@angular/build:application",
    "options": {
      "browser": "src/main.ts",
      "polyfills": [
        "zone.js",
        "buffer"
      ],
      "styles": [
        "node_modules/@siemens/ix/dist/siemens-ix/siemens-ix.css",
        "src/styles.css"
      ]
    }
  }
}
```

---

### 4.2. HTTPS Authentication & 60-Second Keep-Alive Loop (`auth.service.ts`)

```typescript
// src/app/core/services/auth.service.ts
import { Injectable, signal, inject, DestroyRef } from '@angular/core';
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';
import { timer, Subscription } from 'rxjs';
import { WebApiHttpClient, WebApiParams } from '@siemens/simatic-s7-webserver-api';

@Injectable({
  providedIn: 'root',
})
export class AuthService {
  private destroyRef = inject(DestroyRef);
  private keepAliveSub: Subscription | null = null;

  public readonly isAuthenticated = signal<boolean>(false);
  public readonly currentUser = signal<string | null>(null);
  public readonly authToken = signal<string | null>(null);

  // Mandatory HTTPS secure base URL
  private readonly plcBaseUrl = 'https://192.168.0.1';
  private plcClient: WebApiHttpClient | null = null;

  constructor() {
    this.initPlcClient();
  }

  private initPlcClient(): void {
    this.plcClient = new WebApiHttpClient({
      baseURL: this.plcBaseUrl,
      timeout: 5000,
      headers: {
        'Content-Type': 'application/json',
      },
    });
  }

  public getClient(): WebApiHttpClient {
    if (!this.plcClient) {
      this.initPlcClient();
    }
    return this.plcClient!;
  }

  public async login(userName: string, password: string): Promise<boolean> {
    try {
      const client = this.getClient();
      const response = await client.Api.Login({ user: userName, password: password });

      if (response && response.token) {
        this.authToken.set(response.token);
        this.isAuthenticated.set(true);
        this.currentUser.set(userName);

        // Configure client with the received session token
        client.defaults.headers.common['X-Auth-Token'] = response.token;

        // Start the 60-second Keep-Alive ping cycle
        this.startKeepAliveLoop();
        return true;
      }
      return false;
    } catch (error) {
      this.isAuthenticated.set(false);
      this.currentUser.set(null);
      this.authToken.set(null);
      console.error('[AuthService] PLC Login Failed:', error);
      return false;
    }
  }

  public async logout(): Promise<void> {
    try {
      if (this.plcClient && this.isAuthenticated()) {
        await this.plcClient.Api.Logout();
      }
    } catch (error) {
      console.warn('[AuthService] Logout RPC call warning:', error);
    } finally {
      this.stopKeepAliveLoop();
      this.isAuthenticated.set(false);
      this.currentUser.set(null);
      this.authToken.set(null);
    }
  }

  private startKeepAliveLoop(): void {
    this.stopKeepAliveLoop();

    // 60-second ping interval to prevent Siemens Web Server session timeout
    this.keepAliveSub = timer(60000, 60000)
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe({
        next: async () => {
          try {
            if (this.plcClient && this.isAuthenticated()) {
              await this.plcClient.Api.Ping();
              console.log('[AuthService] Keep-Alive Ping sent successfully (60s)');
            }
          } catch (err) {
            console.warn('[AuthService] Keep-Alive failed, session expired:', err);
            await this.logout();
          }
        },
      });
  }

  private stopKeepAliveLoop(): void {
    if (this.keepAliveSub) {
      this.keepAliveSub.unsubscribe();
      this.keepAliveSub = null;
    }
  }
}
```

---

### 4.3. Standardized PLC Data Service with Batch Support (`plc-data.service.ts`)

```typescript
// src/app/core/services/plc-data.service.ts
import { Injectable, inject } from '@angular/core';
import { AuthService } from './auth.service';
import { from, Observable, map } from 'rxjs';

@Injectable({
  providedIn: 'root',
})
export class PlcDataService {
  private authService = inject(AuthService);

  /**
   * Read single PLC tag value via Siemens Web API SDK
   * @param varName Siemens tag name (e.g. '"DB_Tank".Level')
   */
  public readPlcTag<T = any>(varName: string): Observable<T> {
    const client = this.authService.getClient();
    const requestPromise = client.PlcProgram.Read({ var: varName });
    return from(requestPromise).pipe(map((res) => res.value as T));
  }

  /**
   * Read multiple PLC tags in a single batch request to conserve PLC CPU resources
   * @param varNames Array of Siemens tag strings (e.g. ['"DB_Tank".Level', '"DB_Tank".Temperature'])
   */
  public readPlcTags<T extends Record<string, any> = Record<string, any>>(
    varNames: string[]
  ): Observable<T> {
    const client = this.authService.getClient();
    // Execute batch read via SDK
    const batchRequests = varNames.map((varName) => ({
      method: 'PlcProgram.Read',
      params: { var: varName },
    }));

    return from(client.Api.Batch(batchRequests)).pipe(
      map((responses: any[]) => {
        const result: Record<string, any> = {};
        responses.forEach((res, index) => {
          result[varNames[index]] = res.result?.value;
        });
        return result as T;
      })
    );
  }

  /**
   * Write a value to a target PLC tag
   * @param varName Siemens tag name
   * @param value Value to write
   */
  public writePlcTag(varName: string, value: any): Observable<boolean> {
    const client = this.authService.getClient();
    const requestPromise = client.PlcProgram.Write({ var: varName, value });
    return from(requestPromise).pipe(map(() => true));
  }
}
```

---

### 4.4. Standalone Component with Siemens iX Widgets & Declarative Polling (`overview-tank.component.ts`)

```typescript
// src/app/features/overview-tank/overview-tank.component.ts
import { Component, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { toSignal } from '@angular/core/rxjs-interop';
import { timer, switchMap, catchError, of } from 'rxjs';
import {
  IxCard,
  IxCardContent,
  IxCardTitle,
  IxTypography,
  IxProgressIndicator,
  IxIcon,
} from '@siemens/ix-angular/standalone';
import { iconRefresh } from '@siemens/ix-icons/icons';
import { PlcDataService } from '../../core/services/plc-data.service';

@Component({
  selector: 'app-overview-tank',
  standalone: true,
  imports: [
    CommonModule,
    IxCard,
    IxCardContent,
    IxCardTitle,
    IxTypography,
    IxProgressIndicator,
    IxIcon,
  ],
  template: `
    <div class="tank-overview-container">
      <ix-card class="tank-card">
        <ix-card-title>
          <div class="d-flex justify-content-between align-items-center">
            <span>Water Storage Tank (Tank 01)</span>
            <span class="status-indicator">● Live</span>
          </div>
        </ix-card-title>
        
        <ix-card-content>
          <div class="level-metric">
            <ix-typography format="label-lg" class="text-muted">Current Level:</ix-typography>
            <ix-typography format="display-sm" bold color="primary">
              {{ tankLevel() }}%
            </ix-typography>
          </div>

          <div class="progress-section">
            <ix-progress-indicator 
              [value]="tankLevel()" 
              [status]="tankLevel() > 90 ? 'critical' : (tankLevel() > 70 ? 'alarm' : 'normal')"
              aria-label="Tank level progress indicator">
            </ix-progress-indicator>
          </div>

          <div class="scan-info">
            <ix-icon [name]="icons.refresh" size="16"></ix-icon>
            <ix-typography format="caption">Scan Interval: 1000ms (HTTPS)</ix-typography>
          </div>
        </ix-card-content>
      </ix-card>
    </div>
  `,
  styles: [`
    .tank-overview-container {
      padding: 1.5rem;
      max-width: 480px;
    }
    .tank-card {
      width: 100%;
    }
    .level-metric {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 1rem;
    }
    .status-indicator {
      font-size: 0.85rem;
      color: var(--theme-color-success, #2d9d78);
      font-weight: bold;
    }
    .progress-section {
      margin-bottom: 1rem;
    }
    .scan-info {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      color: var(--theme-color-soft-text, #78828c);
    }
  `],
})
export class OverviewTankComponent {
  private plcDataService = inject(PlcDataService);

  readonly icons = {
    refresh: iconRefresh,
  } as const;

  // Declarative, leak-proof polling using Angular toSignal
  public readonly tankLevel = toSignal(
    timer(0, 1000).pipe(
      switchMap(() => this.plcDataService.readPlcTag<number>('"DB_Tank".Level')),
      catchError((err) => {
        console.error('[OverviewTank] Polling Error:', err);
        return of(0);
      })
    ),
    { initialValue: 0 }
  );
}
```

---

## 5. Quality Assurance Checklist

- [ ] **100% Standalone:** No `NgModule` declarations exist; all components and routes use standalone configurations.
- [ ] **Siemens iX Integration:** UI widgets, grids, and themes utilize `@siemens/ix-angular/standalone`, `@siemens/ix-echarts`, and `@siemens/ix-aggrid`.
- [ ] **Batch Tag Reading:** Multiple tag reads are consolidated via batch calls (`Api.Batch` / multi-variable arrays) to prevent PLC communication CPU saturation.
- [ ] **Encrypted Communication:** All PLC endpoints use HTTPS (port 443 with TLS/SSL).
- [ ] **No Legacy AWP:** Legacy template-based HTML commands (`<!-- AWP_In_Variable ... -->`) are completely excluded.
- [ ] **Memory Leak Prevention:** Polling observables use `toSignal()` or `takeUntilDestroyed()` to automatically tear down subscriptions.
- [ ] **Session Keep-Alive:** The 60-second Keep-Alive ping cycle in `AuthService` is started on login and stopped on logout/destroy.
- [ ] **Token Authentication:** The `X-Auth-Token` is properly extracted upon login and passed in subsequent JSON-RPC Web API headers.
# Soil Health Monitoring Elements

## One-sentence benefit

Helps land and environmental teams assess soil risks and coordinate practical improvements.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Soil Health Monitoring Elements](docs/screenshot.png)

## Main features

- See soil assessment areas and their current progress.
- Search by area, region, owner, or status.
- Add a new assessment and give it a priority.
- Move each assessment through review and approval.
- Reuse the screen elements in different web applications.

## Technology used

Lit, TypeScript, Web Components, Shadow DOM, Vite, Spring Boot, and Java.

## Installation instructions

Install Node.js 20 or newer and Java 21. Run the Java service and browser application in separate terminals.

```bash
cd backend
mvn spring-boot:run
```

```bash
npm ci
npm run dev
```

Open `http://localhost:5173`.

## Commercial licensing/contact

For commercial use, licensing, or a tailored demonstration, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

Erosion, contamination, and falling soil carbon can affect farming, nature, construction, and public health. Environmental agencies, laboratories, land managers, city teams, and remediation specialists use these elements to coordinate assessment and action.

## Key workflows

Review soil areas, search by place or owner, add an assessment, set its priority, and move it forward as evidence and decisions become available.

## Lit and Web Components highlights

The product is built from reusable web elements with their own protected styles and clear inputs and events. These elements can be used in React, Vue, Angular, or a normal web page. Automated checks cover element display and behaviour.

## Java backend highlights

The Java service lists, searches, creates, and updates real soil assessment records. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser elements call the Java service. The service checks and stores each assessment, then sends the saved information back so the list updates.

## Accessibility and responsive behaviour

Native buttons and inputs support keyboards, status uses readable text, focus is visible, and the element layout adapts to narrow and wide host pages.

## Verification commands

```bash
npm test -- --run
npm run build
cd backend && mvn test package
```

## Structure

- `src` contains the reusable web elements, shared controller, and tests.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and product demo.

## Tradeoffs

The example stores information in memory for easy setup. A production version would use secure identity, a database, laboratory evidence, map data, permissions, and audit history.

## Roadmap

Add soil districts, sampling schedules, erosion and contamination measures, evidence uploads, remediation plans, funding tracking, and public progress reports.


# Vyniarska Retouch: case study

Portfolio site for a professional photo retoucher, with a private admin panel for managing its content.
Angular 19 with server-side rendering, running on Firebase.

**Live:** [retouch-sashavyniarska.com](https://retouch-sashavyniarska.com)

> The source code is private: this is a client's live site. This page explains how it works and shows two excerpts. I can walk through the full code on a call or in an interview.

![Home page](images/home.jpg)

## The task

The first version kept every image and project in one TypeScript file, so each new photo needed a developer and a deploy.
The site was also nearly invisible in search, and its mobile LCP was 7.1 s.

What changed:

- **The owner edits the content.** Sections, projects, photos and page texts live in Firestore and are managed in the admin panel.
- **Search engines get complete pages.** Every public page is rendered on the server with its own metadata, canonical URL and JSON-LD. Unknown addresses return a real 404.
- **Photos load faster on phones.** The browser picks from several image sizes through `srcset`.

| PageSpeed Insights | Before | After redesign |
|---|---|---|
| Mobile performance | 74 | 91 |
| Mobile LCP | 7.1 s | 3.5 s |
| Desktop performance | 95 | 100 |

Both were measured on production: "before" in July 2026, "after" in December 2026.

## The site

![Project page with a photo grid](images/project.jpg)

<p>
  <img src="images/mobile-home.jpg" width="300" alt="Home page on a phone">
  <img src="images/mobile-project.jpg" width="300" alt="Project page on a phone">
</p>

- Sections and projects with dynamic routes and a menu built from the data
- Custom gallery component with grid and masonry layouts, no layout library
- Lightbox that opens with the cached thumbnail, then swaps in the full image
- Sitemap generated on request from Firestore

## The admin panel

The panel is in Russian, for its owner. Sections and projects can be created, edited, hidden and reordered by dragging:

![Admin panel: list of projects in the Brands section](images/admin-projects.png)

Photos of a project, with alt text, order and the cover:

![Admin panel: photos of a project, one marked as the cover](images/admin-photos.jpg)

## How it works

```mermaid
flowchart TB
  V[Visitor] --> H[Firebase Hosting CDN]
  H -->|cache miss| F[Cloud Function: Angular SSR]
  F --> M[In-memory cache, 60 s]
  M -->|miss| D[(Firestore)]
  O[Owner in the admin panel] -->|content| D
  O -->|resized photos| S[(Cloud Storage)]
  V -->|images| S
```

The CDN and the function each cache for 60 seconds, so edits appear within minutes without a deploy. `TransferState` hands the server's data to the browser, which avoids a second Firestore request.

## Two excerpts

Both are shortened for reading. In the second one, `saveOriginal` and `saveCopy` stand for code that is left out here.

### A real 404 from inside the app

Only Firestore knows which addresses exist, so the server cannot decide on a 404 before Angular renders. The route resolver looks the project up and shows the not-found page without changing the URL. A project opened under the wrong section is also a 404, otherwise it would have duplicate addresses.

```ts
export const projectResolver: ResolveFn<ProjectDoc> = (route, state) => {
  const router = inject(Router);
  return from(inject(PortfolioDataService).getProject(route.paramMap.get('id')!)).pipe(
    map((project) =>
      project && project.sectionId === route.paramMap.get('section')
        ? project
        : new RedirectCommand(router.createUrlTree(['/not-found']), { browserUrl: state.url }),
    ),
  );
};
```

The not-found page then sets the response status through an injection token. The server creates that object for each request and reads it after rendering:

```ts
// not-found-page.component.ts
const status = inject(RESPONSE_STATUS, { optional: true }); // absent in the browser
if (status) status.code = 404;

// server.ts
const status: ResponseStatus = { code: 200 };
commonEngine
  .render({
    bootstrap,
    url,
    documentFilePath: indexHtml,
    providers: [{ provide: RESPONSE_STATUS, useValue: status }],
  })
  .then((html) => res.status(status.code).send(html));
```

### Resizing photos before upload

The owner uploads files of several megabytes. The browser scales them on a canvas first, so there is no image-processing function to run or pay for. If a smaller copy fails, the photo itself is still saved.

```ts
async uploadPhoto(folder: string, file: File): Promise<UploadedPhoto> {
  const path = buildStoragePath(folder, file.name);
  const original = await this.saveOriginal(path, file); // at most 1000 px on the longest side
  const result: UploadedPhoto = { ...original, variantFailed: false };

  for (const target of [MOBILE_TARGET_WIDTH, LARGE_TARGET_WIDTH]) {
    if (original.width <= target) continue; // a copy wider than the original is useless
    try {
      const copy = await this.resizer.resizeToWidth(file, target);
      if (copy) await this.saveCopy(result, path, target, copy);
    } catch {
      result.variantFailed = true; // the admin panel shows a warning
    }
  }
  return result;
}
```

## Quality

- 234 unit tests and 9 script tests
- GitHub Actions runs the tests and a production build on every pull request

## Stack

Angular 19 (standalone components, signals, SSR and hydration), TypeScript, RxJS, SCSS, Angular CDK, Firebase (Hosting, Cloud Functions, Firestore, Auth, Storage), Jasmine and Karma, GitHub Actions.

---

All rights reserved. Photographs belong to their respective owners.

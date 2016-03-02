## Thoughts on verbosity and the plethora of conventions within and amongst the various denizens of the file-naming community

or

### The case for brevity

In a component based architecture, pretty much everything _is_ a component which may consist of associated services, pipes and sub-components (typically not more than 3 levels deep and exhibiting a preference for composition via Import from npm).

For example:

```
src
├── app
│   ├── components
│   │   ├── about
│   │   │   ├── index.ts
│   │   │   ├── spec.ts
│   │   │   ├── style.scss
│   │   │   └── template.html
│   │   └── home
│   │       ├── components
│   │       │   └── my-sub-component
│   │       │       ├── index.ts
│   │       │       ├── services
│   │       │       │   └── other
│   │       │       │       ├── index.ts
│   │       │       │       └── spec.ts
│   │       │       ├── spec.ts
│   │       │       ├── style.scss
│   │       │       └── template.html
│   │       ├── index.ts
│   │       ├── pipes
│   │       │   ├── index.ts
│   │       │   └── spec.ts
│   │       ├── services
│   │       │   └── my-service
│   │       │       ├── index.ts
│   │       │       └── spec.ts
│   │       ├── spec.ts
│   │       ├── style.scss
│   │       └── template.html
│   ├── index.ts
│   ├── spec.ts
│   ├── services
│   │   └── api
│   │       ├── index.ts
│   │       └── spec.ts
│   ├── style.scss
│   └── template.html
├── bootstrap.ts
└── vendor.ts
```

As with 'component-name/index.ts', which has the shorthand:

  'component-name' 

omitting the '.component' part of:

  'component-name/component-name.component.ts' 

   or

  'component-name/index.component.ts'

serves to reduce clutter and improve readability.

Any ambiguity over what type of object (component, service, pipe) is removed by referencing the files grandparent rather than repeating '.component.' over and over.
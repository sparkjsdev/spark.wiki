Spark builds are served via Github pages from the [releases repo](https://github.com/sparkjsdev/releases/spark)

## Release a new version

1. Create directory following [semantic versioning convention](https://github.com/sparkjsdev/releases): `MAJOR.MINOR.PATCH` e.g `0.1.10`

2. Run `npm run build`

3. Copy `dist` content into version directory created above. 

4. Push into `main` to publish.

Note: **For `experimental` or `preview` releases follow steps above but push into the corresponding [experimental and preview directories](https://github.com/sparkjsdev/releases/tree/main/spark)**
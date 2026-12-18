# ET365 sample data for the KB host

Upload both files, unchanged, to the folder that `SAMPLE_DATA_BASE_URL` points at
(`src/webparts/em365/components/UtilityFunctions/RemoteSampleData.ts`), currently:

    https://kb.hr365.us/ET365/sample-data/

| File | Used for | Size |
|---|---|---|
| `ET365CountryData.json` | Country / State / City dropdowns (organization, tax invoice forms) | ~2.2 MB |
| `ET365DefaultCountryStatesCities.json` | Default country list written to the `HR365ETSettings` list on first setup | ~0.7 MB |

Requirements on the host
- Served over HTTPS as `application/json`, UTF-8.
- CORS: `Access-Control-Allow-Origin` must allow the SharePoint origins (`*` is fine, the app sends no credentials).
- Enable gzip/brotli (compresses the 2.2 MB file to ~0.8 MB).
- Any change to a file needs a cache bust or short cache lifetime; the app loads each file once per page load.

If the folder differs, tell the dev team so `SAMPLE_DATA_BASE_URL` can be updated (one constant).

## `ET365CountryData.json` format
Array of countries, each:

    [countryName, countryCode, currencyCode, currencySymbol, [ [stateName, stateCode, [cityName, ...]], ... ]]

The app rebuilds `{ value: "Name<LRM>-<LRM>CODE", label: "Name", ... }` from this, where `<LRM>` is U+200E.
Do not reformat or re-encode the data; the Unicode names must stay UTF-8.

## `ET365DefaultCountryStatesCities.json` format
Plain array of `{ label, currency, iso2, iso3, currency_symbol, phone_code?, states: [{ label, iso2?, iso3?, cities: [{ label }] }] }`,
stored as-is in the settings list.

# Changelog

## [4.4.12](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.11...smbackend-v4.4.12) (2027-01-02)


### Dependencies

* Bump sqlparse from 0.6.0 to 0.6.1 ([5d03fbc](https://github.com/City-of-Helsinki/smbackend/commit/5d03fbc8290c8874d5e556c7e6f8f4282db3c706))

## [4.4.11](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.10...smbackend-v4.4.11) (2026-12-16)


### Bug Fixes

* Support django 5.2.19 and above ([ad6e269](https://github.com/City-of-Helsinki/smbackend/commit/ad6e269824094c456436d8bfac9f69650aaaa0f6))


### Dependencies

* Bump django from 5.2.17 to 5.2.20 ([b360bd8](https://github.com/City-of-Helsinki/smbackend/commit/b360bd83a1ed11ca180c1c46df40e61aaa9c3756))

## [4.4.10](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.9...smbackend-v4.4.10) (2026-12-09)


### Performance Improvements

* Add "value" to select_related to reduce n+1 queries ([d614ec2](https://github.com/City-of-Helsinki/smbackend/commit/d614ec21e62038450f2c4216348aa398db458aec))

## [4.4.9](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.8...smbackend-v4.4.9) (2026-11-10)


### Dependencies

* Bump django-helusers from 1.3.0 to 1.3.2 ([4f45f92](https://github.com/City-of-Helsinki/smbackend/commit/4f45f92628d07d6817629e7ac7fbcc932edfc9f7))
* Bump oauthlib from 4.0.0 to 4.0.1 ([f399ad6](https://github.com/City-of-Helsinki/smbackend/commit/f399ad6cce62442a2c28bb3bc1b3bb23772ff097))
* Bump social-auth-core from 5.2.0 to 6.2.0 ([d877094](https://github.com/City-of-Helsinki/smbackend/commit/d877094a696f9acddfacf8c97cab7aa2f820baf2))

## [4.4.8](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.7...smbackend-v4.4.8) (2026-10-26)


### Dependencies

* Bump djangorestframework from 3.18.0 to 3.18.2 ([6169a51](https://github.com/City-of-Helsinki/smbackend/commit/6169a5177e95bc02edfe6b9ce209c785f9db5466))

## [4.4.7](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.6...smbackend-v4.4.7) (2026-10-23)


### Bug Fixes

* Bump uv version to 0.13.5 ([c3827fd](https://github.com/City-of-Helsinki/smbackend/commit/c3827fdb203daf9dfb6571c7bb2e6b9373635156))


### Dependencies

* Bump certifi to 2026.10.19 ([0e8f63b](https://github.com/City-of-Helsinki/smbackend/commit/0e8f63b916231aee8771dd971e95f0f8b6337862))
* Remove redundant jedi declaration ([2de1d6c](https://github.com/City-of-Helsinki/smbackend/commit/2de1d6c0edd0d33efc43dfefaacfd88533bc561b))
* Remove redundant parso declaration ([eeff3c9](https://github.com/City-of-Helsinki/smbackend/commit/eeff3c944c697774d38179264e864731dfbe6afb))
* Remove unused lxml dependency ([0cc2ca4](https://github.com/City-of-Helsinki/smbackend/commit/0cc2ca45c38298ebbf54f2ba38034928e978677a))
* Remove unused python-dateutil dependency ([e1a65ce](https://github.com/City-of-Helsinki/smbackend/commit/e1a65ce625201bc9a24a1212e993a6cb20bcd8e7))
* Remove unused requests-cache dependency ([7b91948](https://github.com/City-of-Helsinki/smbackend/commit/7b91948e2c53a67e1d1d155f6577c6bba28a3e4f))

## [4.4.6](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.5...smbackend-v4.4.6) (2026-10-14)


### Dependencies

* Bump oauthlib from 3.3.1 to 4.0.0 ([bab90e3](https://github.com/City-of-Helsinki/smbackend/commit/bab90e3ef0dfafcbe38d15c44081b667b2240f0f))
* Upgrade django-helusers and related dependencies ([3297ca9](https://github.com/City-of-Helsinki/smbackend/commit/3297ca987c28c1571dbb0b68ec592a931d3150a5))

## [4.4.5](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.4...smbackend-v4.4.5) (2026-10-01)


### Dependencies

* Bump pyjwt from 2.13.0 to 2.15.0 ([5abc81f](https://github.com/City-of-Helsinki/smbackend/commit/5abc81fbdd4a32dd67220a654db75627d5994f20))

## [4.4.4](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.3...smbackend-v4.4.4) (2026-08-25)


### Bug Fixes

* Retrieve only the first element with next(iter(iterable)) ([78f40ab](https://github.com/City-of-Helsinki/smbackend/commit/78f40abf1c2acd89ca20cd80dea2ce3ffff272b9))
* Use '[[' instead of '[' for conditional tests ([c09a01c](https://github.com/City-of-Helsinki/smbackend/commit/c09a01c1f43f39203a1ea0986f4ab7dbecb42458))
* Use self.filter instead of builtin filter in ServiceMapping.__str__ ([c85d2db](https://github.com/City-of-Helsinki/smbackend/commit/c85d2dbf40dea112b40da7ddf3c55de0690cb9a5))
* Validate accessibility_rules.py CLI file paths ([8e93cb4](https://github.com/City-of-Helsinki/smbackend/commit/8e93cb41141b42c4175f65f89b22adc9ba0e346a))


### Dependencies

* Replace pytz with zoneinfo ([e0b8658](https://github.com/City-of-Helsinki/smbackend/commit/e0b8658a2e713ef0665b1d8369218e83af746a8a))
* Update uv and packages ([b1a70d9](https://github.com/City-of-Helsinki/smbackend/commit/b1a70d9bb6b62de1c7c70b496c0d7a9523127e54))

## [4.4.3](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.2...smbackend-v4.4.3) (2026-08-12)


### Bug Fixes

* **search:** Treat '|' surrounded by spaces as literal, not OR ([a38347e](https://github.com/City-of-Helsinki/smbackend/commit/a38347e855f2ba76f7534d6977122e5f72dcebdf))


### Dependencies

* Bump django from 5.2.15 to 5.2.16 ([1375bc6](https://github.com/City-of-Helsinki/smbackend/commit/1375bc6a84e8bcb629c194ed416587273bb2878c))
* Update uv and packages ([60f4b23](https://github.com/City-of-Helsinki/smbackend/commit/60f4b23386b9bc7972050a5cbd80bf62a21c08e6))

## [4.4.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.1...smbackend-v4.4.2) (2026-08-06)


### Dependencies

* Bump cryptography from 48.0.1 to 50.0.0 ([8551faa](https://github.com/City-of-Helsinki/smbackend/commit/8551faa2b709f4aab05a337418b859e756967195))

## [4.4.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.4.0...smbackend-v4.4.1) (2026-08-04)


### Performance Improvements

* **api:** Eliminate N+1 queries in unit endpoint ([a5ca7e4](https://github.com/City-of-Helsinki/smbackend/commit/a5ca7e497bce6d0a9e664c0c2c95c9604bc2b255))


### Dependencies

* Bump pyasn1 from 0.6.3 to 0.6.4 ([a56ab01](https://github.com/City-of-Helsinki/smbackend/commit/a56ab01d375d84ebb9a62f3bf21dc2e51b29bda8))

## [4.4.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.3.1...smbackend-v4.4.0) (2026-06-26)


### Features

* Add Espoo school district importer ([5ccc40b](https://github.com/City-of-Helsinki/smbackend/commit/5ccc40b8e367f1a387bddf9d26ae6209297b09fb))


### Bug Fixes

* **espoo-school-district-importer:** Normalize WFS GML SRS name ([9d222ca](https://github.com/City-of-Helsinki/smbackend/commit/9d222ca04213274db9c1ff20b56ffd7aae942ecc))
* **release-please:** Update uv.lock TOML JSONPath ([7ecb521](https://github.com/City-of-Helsinki/smbackend/commit/7ecb521d84572cd51a2c4628ac5e27f76551de99))
* **search:** Handle null geometry values in serializer ([9287805](https://github.com/City-of-Helsinki/smbackend/commit/9287805950ab7b01912abd196eb6a23f506c248e))


### Dependencies

* Bump cryptography from 48.0.0 to 48.0.1 ([6189264](https://github.com/City-of-Helsinki/smbackend/commit/61892643f9c982e17c687afdc7b125ac4716b89c))
* Move ipython to dev-dependencies ([50c94af](https://github.com/City-of-Helsinki/smbackend/commit/50c94afe774f301f3aa3aa5b62716cd85ea9e6c0))
* Update pre-commit tool versions ([781e73c](https://github.com/City-of-Helsinki/smbackend/commit/781e73c0256208b40c42f1a770b8a954f55b4fe4))

## [4.3.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.3.0...smbackend-v4.3.1) (2026-06-12)


### Dependencies

* Update pre-commit tool versions ([34afb70](https://github.com/City-of-Helsinki/smbackend/commit/34afb704fe4913d07e8ae5b3cef36cb37ac6d4b5))

## [4.3.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.2.0...smbackend-v4.3.0) (2026-06-10)


### Features

* **observations:** Add UiRas water temperature source ([4e5a552](https://github.com/City-of-Helsinki/smbackend/commit/4e5a552c7c8188b53667c1330f82f06baa9e34e7))

## [4.2.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.1.3...smbackend-v4.2.0) (2026-06-08)


### Features

* **observations:** Add sensor water temperature via MeasuredObservation ([04d98c8](https://github.com/City-of-Helsinki/smbackend/commit/04d98c80cd79ba7c01d97bf7ec2229e5cfa7f09d))


### Bug Fixes

* **api:** Validate 'service' query parameter is numeric ([6e30cc8](https://github.com/City-of-Helsinki/smbackend/commit/6e30cc8af3fd585c0b79064d58edac14d55185ff))
* **search:** Serialize Point objects in include handler ([4cc567a](https://github.com/City-of-Helsinki/smbackend/commit/4cc567a3c6083cdcc764c9aa3c73225a5bd352c3))


### Dependencies

* Bump idna from 3.10 to 3.15 ([70fdaa2](https://github.com/City-of-Helsinki/smbackend/commit/70fdaa2cc3e0d2d331134deb5d6c80107bcb2ff1))

## [4.1.3](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.1.2...smbackend-v4.1.3) (2026-05-27)


### Bug Fixes

* **api:** Prevent KeyError in KmlRenderer for 400 and higher statuscodes ([a328ef6](https://github.com/City-of-Helsinki/smbackend/commit/a328ef6354964f1beca9680879545795ede661dd))
* Import Helsinki divisions weekly ([92572a3](https://github.com/City-of-Helsinki/smbackend/commit/92572a3248d77307a0f89446ec1578e957eb7a7e))
* **lipas_import:** Add retry and error handling for WFS datasource fetch ([b19b497](https://github.com/City-of-Helsinki/smbackend/commit/b19b49749e0c3cad6743ea1c531c2ae9bf3f9707))
* Resolve provider_type filter string values ([36e2fa8](https://github.com/City-of-Helsinki/smbackend/commit/36e2fa8b33d4549a4ec357990fee988b00837220))

## [4.1.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.1.1...smbackend-v4.1.2) (2026-05-11)


### Dependencies

* Bump django from 5.2.13 to 5.2.14 ([f32a32e](https://github.com/City-of-Helsinki/smbackend/commit/f32a32e03e185c92b7b5cbd711fa5bef86234ade))

## [4.1.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.1.0...smbackend-v4.1.1) (2026-05-06)


### Bug Fixes

* Make RequestStatistic timeframe unique ([0a076b5](https://github.com/City-of-Helsinki/smbackend/commit/0a076b5fde76cf5eefea388a7d6f37bfcf5fd8f1))


### Dependencies

* Bump pip from 26.0 to 26.1 ([ab23dda](https://github.com/City-of-Helsinki/smbackend/commit/ab23ddab11d147b0a5d4a8bbce57f728a367a2f6))

## [4.1.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v4.0.0...smbackend-v4.1.0) (2026-05-06)


### Features

* Add UserAdmin ([9983275](https://github.com/City-of-Helsinki/smbackend/commit/9983275cb297108718346c63c6d0f56c51a763a8))
* Enable AD admin, remove OTP and two_factor ([9501484](https://github.com/City-of-Helsinki/smbackend/commit/9501484f9e5e94cc5583dec985d7f8926086257b))

## [4.0.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.20.0...smbackend-v4.0.0) (2026-05-05)


### ⚠ BREAKING CHANGES

* **users:** migrate to a custom user model

### Features

* **users:** Migrate to a custom user model ([2fd8d1b](https://github.com/City-of-Helsinki/smbackend/commit/2fd8d1b94bdbbcc67b3f38e4f4f6d175fc4baf43))

## [3.20.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.19.3...smbackend-v3.20.0) (2026-05-05)


### Features

* Add a new app for User model ([938fca7](https://github.com/City-of-Helsinki/smbackend/commit/938fca742e8f44907b710c90c1c920919e6ee539))


### Reverts

* Back to main branch of ci-django-api ([0f6e2cb](https://github.com/City-of-Helsinki/smbackend/commit/0f6e2cbd8bae4166d57c7b1830b2086621cb0ef8))

## [3.19.3](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.19.2...smbackend-v3.19.3) (2026-04-22)


### Dependencies

* Bump lxml from 6.0.2 to 6.1.0 ([b9cde40](https://github.com/City-of-Helsinki/smbackend/commit/b9cde40c1c08161cc5650f3652e4df197b0a010e))

## [3.19.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.19.1...smbackend-v3.19.2) (2026-04-14)


### Dependencies

* Bump pytest from 8.4.2 to 9.0.3 ([0b11ab4](https://github.com/City-of-Helsinki/smbackend/commit/0b11ab4adccb737d9a533042e52b5bbb5f774664))

## [3.19.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.19.0...smbackend-v3.19.1) (2026-04-09)


### Dependencies

* Bump django from 5.2.12 to 5.2.13 ([a665b21](https://github.com/City-of-Helsinki/smbackend/commit/a665b21b24b06a387c0d95f52f6c800c105b087c))

## [3.19.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.18.0...smbackend-v3.19.0) (2026-04-01)


### Features

* Use django-helsinki-health-endpoints for readiness and healthz ([410b16b](https://github.com/City-of-Helsinki/smbackend/commit/410b16b701ea289e2b3c8e49548097d97e5eb2df))


### Dependencies

* Bump pygments ([47ab51c](https://github.com/City-of-Helsinki/smbackend/commit/47ab51c88a0113ba83ec74989fad0ec3ca49b3b8))
* Bump requests from 2.32.5 to 2.33.0 ([5381363](https://github.com/City-of-Helsinki/smbackend/commit/5381363b79db2523525df058b7b1c5ff62c2b7e5))

## [3.18.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.17.0...smbackend-v3.18.0) (2026-03-19)


### Features

* **lipas_import:** Add Siuntio and Inkoo to Lipas-imports ([782fd94](https://github.com/City-of-Helsinki/smbackend/commit/782fd9485f51257ac3d98121339e53ab58632805))


### Bug Fixes

* **lipas_import_3d:** Skip corrupted GML features and fix WFS 3D parsing ([a320056](https://github.com/City-of-Helsinki/smbackend/commit/a320056a2a7ec44530c33063e323d194ac11a641))

## [3.17.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.16.0...smbackend-v3.17.0) (2026-03-09)


### Features

* Import Espoo divisions once a week ([8b523bb](https://github.com/City-of-Helsinki/smbackend/commit/8b523bbb4d604c92972e7cb0b3a379bd76caa52a))


### Bug Fixes

* Handle missing ServiceNodes in unit count aggregation ([f5a00d8](https://github.com/City-of-Helsinki/smbackend/commit/f5a00d8b693be9101abc4d548fd9f543277d742e))


### Dependencies

* Bump django-munigeo ([b8e92dc](https://github.com/City-of-Helsinki/smbackend/commit/b8e92dc2206f37e57a24c7ace8e6d7c8db7ea2a4))

## [3.16.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.15.3...smbackend-v3.16.0) (2026-03-05)


### Features

* Add manual maintenance organization override for specific units ([4fe1616](https://github.com/City-of-Helsinki/smbackend/commit/4fe1616ad02041b1548c2fbb4fe58b8c96961f36))


### Dependencies

* Bump django from 5.2.11 to 5.2.12 ([fbbf602](https://github.com/City-of-Helsinki/smbackend/commit/fbbf602c2323fe7a87c6adacc619e4ee0ded6a5c))

## [3.15.3](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.15.2...smbackend-v3.15.3) (2026-02-18)


### Dependencies

* Bump sqlparse from 0.5.3 to 0.5.4 ([ddf7299](https://github.com/City-of-Helsinki/smbackend/commit/ddf7299e5cc4629eeefd4c9edd30fdeedecb20eb))

## [3.15.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.15.1...smbackend-v3.15.2) (2026-02-13)


### Bug Fixes

* Mock geocode_address in test_address_filter ([85ad493](https://github.com/City-of-Helsinki/smbackend/commit/85ad493b80e6fa317731a79d8ddccb5f9646c24c))
* Prevent SQL injection in search queries ([11a0ae7](https://github.com/City-of-Helsinki/smbackend/commit/11a0ae7143689286750c9086f237b21bd242dca7))
* **search:** Sanitize search query operands better ([b5032c6](https://github.com/City-of-Helsinki/smbackend/commit/b5032c63ae1ef17c52e8ead2dab9b94b26a4c162))

## [3.15.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.15.0...smbackend-v3.15.1) (2026-02-10)


### Bug Fixes

* **services:** Eliminate n+1 query in unit detail endpoint ([6bb0d8f](https://github.com/City-of-Helsinki/smbackend/commit/6bb0d8f1c552c418444d3c0cfc97cb43b73e845f))


### Performance Improvements

* **search:** Optimize service and unit queries in API ([34fb0da](https://github.com/City-of-Helsinki/smbackend/commit/34fb0da84696ef330b53720f6e69ce0fa567e099))

## [3.15.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.14.1...smbackend-v3.15.0) (2026-02-06)


### Features

* **vantaa parking areas:** Support MultiLineString and fix pagination ([a879ec3](https://github.com/City-of-Helsinki/smbackend/commit/a879ec3667804d0049a3a6ef5cc999a082a992b4))

## [3.14.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.14.0...smbackend-v3.14.1) (2026-02-05)


### Dependencies

* Bump django from 5.2.9 to 5.2.11 ([06042bd](https://github.com/City-of-Helsinki/smbackend/commit/06042bd5bd6ebdc561982e9498a837377ba6eec5))
* Bump pip from 25.2 to 26.0 ([b9c43ce](https://github.com/City-of-Helsinki/smbackend/commit/b9c43cec626abeea8f128366ad2157913343a26b))

## [3.14.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.13.0...smbackend-v3.14.0) (2026-01-28)


### Features

* **services:** Add retry logic and timeout to external API calls ([3835300](https://github.com/City-of-Helsinki/smbackend/commit/383530073731cf991fe5a6309126639c56d06136))


### Performance Improvements

* Optimize unit filtering queries ([470fb17](https://github.com/City-of-Helsinki/smbackend/commit/470fb17af20325ffdc177bf46acccb9f7b8db378))


### Dependencies

* Bump wheel from 0.45.1 to 0.46.2 ([1e2d0c8](https://github.com/City-of-Helsinki/smbackend/commit/1e2d0c82d5d3da99b6c83bbf2071fe329319ae73))

## [3.13.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.12.0...smbackend-v3.13.0) (2026-01-22)


### Features

* Update indoor facility accessibility rules ([2b66175](https://github.com/City-of-Helsinki/smbackend/commit/2b661758339142f899c9228b84306db505f328d9))
* Update outdoor sports facility accessibility rules ([8eabf34](https://github.com/City-of-Helsinki/smbackend/commit/8eabf340f500f945d1f9b7581bd31171ec88c74e))


### Bug Fixes

* **accessibility:** Add null check for variable_path ([e19a39d](https://github.com/City-of-Helsinki/smbackend/commit/e19a39d29cc64ed09d2a38bee1efb4a722a5cc7e))


### Dependencies

* Bump django-munigeo ([7481db2](https://github.com/City-of-Helsinki/smbackend/commit/7481db2717d1228514154e21f190a143ffe67fc9))

## [3.12.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.11.0...smbackend-v3.12.0) (2026-01-12)


### Features

* Update accessibility rules ([f9190bf](https://github.com/City-of-Helsinki/smbackend/commit/f9190bfb1fb0948d87d76f2912e5eeb0aa309a72))
* Update sledding initial observable props ([3169af2](https://github.com/City-of-Helsinki/smbackend/commit/3169af2820dbaaaa433d5bf14debebc22c47192f))


### Bug Fixes

* Add explicit PROJECTION_SRID-setting ([303f554](https://github.com/City-of-Helsinki/smbackend/commit/303f554cdf15698a93b92351103b0ace2a77fcbb))
* Add import data path to settings ([63d4f3d](https://github.com/City-of-Helsinki/smbackend/commit/63d4f3dbf9f852ec64af3841f11b835521bf8aca))
* Include only active units to search view ([6c9f9d2](https://github.com/City-of-Helsinki/smbackend/commit/6c9f9d2b05b2d0c5836f966906b9f549e048ba7a))
* Return use of certain base image ([38edd25](https://github.com/City-of-Helsinki/smbackend/commit/38edd2574b685a5ef0337bf5e085b7f88ee423d0))
* Update sledding initial observable props ([db9fbfe](https://github.com/City-of-Helsinki/smbackend/commit/db9fbfe8ecf96d31df0b2b9ba4ca7f0078e66ae2))
* Update Vantaa stat-districts forecast import ([8a51dfc](https://github.com/City-of-Helsinki/smbackend/commit/8a51dfcb9b1bc692167ecf5156cbd7e73a0b874c))
* Use latest base image ([ab6418c](https://github.com/City-of-Helsinki/smbackend/commit/ab6418c16047d069ddd97f0a835018ee50d4a328))
* Use latest base image ([#357](https://github.com/City-of-Helsinki/smbackend/issues/357)) ([523dc5d](https://github.com/City-of-Helsinki/smbackend/commit/523dc5d53f8a3c2f0e9d0ed69035a289fa2eb9ea))


### Dependencies

* Bump django-munigeo ([9782f6d](https://github.com/City-of-Helsinki/smbackend/commit/9782f6d3f012d7f5de6d433c295ca7957fab3c65))

## [3.11.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.10.1...smbackend-v3.11.0) (2025-12-09)


### Features

* Allow Sentry uWSGI-plugin to be optional ([22694c0](https://github.com/City-of-Helsinki/smbackend/commit/22694c0c371fa25dfed6b02819a287e949c101f6))


### Bug Fixes

* Use certain base image for older gdal ([c3c3d86](https://github.com/City-of-Helsinki/smbackend/commit/c3c3d86ad2129c48633294b6141a762bd3408200))

## [3.10.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.10.0...smbackend-v3.10.1) (2025-12-04)


### Dependencies

* Bump django from 5.2.8 to 5.2.9 ([68eeae5](https://github.com/City-of-Helsinki/smbackend/commit/68eeae5151e6ca753751900ca416e074ad597b94))

## [3.10.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.9.1...smbackend-v3.10.0) (2025-11-12)


### Features

* Change logging format to json ([b639314](https://github.com/City-of-Helsinki/smbackend/commit/b6393143214f904192dc1a36a7b886d71fd69205))
* Configure uwsgi for json logging ([b844fed](https://github.com/City-of-Helsinki/smbackend/commit/b844fedbd71ad62b136ec6cc88ec638c221e45eb))
* Enable request id logging ([21a2da9](https://github.com/City-of-Helsinki/smbackend/commit/21a2da937689ec7f8907c6f1ba98222e1b3ff27d))
* Remove release notes script ([8379d72](https://github.com/City-of-Helsinki/smbackend/commit/8379d72727ede64f9e95445b94bc47afc61b74bf))


### Dependencies

* Bump pip-tools ([c2dabfd](https://github.com/City-of-Helsinki/smbackend/commit/c2dabfd7ace5397aee7d880bea2b6d5566710372))
* Move ipython to main requirements for improved console ([698643e](https://github.com/City-of-Helsinki/smbackend/commit/698643ee2731577df638e2ee305cf5ce71c2d86c))
* Remove ruff from dev requirements ([fd2fb8b](https://github.com/City-of-Helsinki/smbackend/commit/fd2fb8b2cc15f630382ed5a391bd863ee3095d65))

## [3.9.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.9.0...smbackend-v3.9.1) (2025-11-10)


### Dependencies

* Bump django from 5.2.7 to 5.2.8 ([62ff365](https://github.com/City-of-Helsinki/smbackend/commit/62ff36577c9bd21a2a6ac5ad06ca7b692d528678))
* Bump pip from 25.2 to 25.3 ([27ace72](https://github.com/City-of-Helsinki/smbackend/commit/27ace7297260cda889c3d034c6e63bb64bc0ef17))

## [3.9.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.8.2...smbackend-v3.9.0) (2025-11-03)


### Features

* Allow dynamic sentry trace ignore paths ([d66f861](https://github.com/City-of-Helsinki/smbackend/commit/d66f861995627245e9d19977a54221523235f80c))


### Bug Fixes

* Remove 'py-call-uwsgi-fork-hooks'-option ([9b09a11](https://github.com/City-of-Helsinki/smbackend/commit/9b09a11e0073f9306b6d0f4bc8a5e447c6112816))
* Update uwsgi-config for Sentry ([ee45ee1](https://github.com/City-of-Helsinki/smbackend/commit/ee45ee1cba143487b4cea9f7b2a131ce6db0b480))


### Dependencies

* Bump sentry-sdk and uwsgi versions ([0b87d52](https://github.com/City-of-Helsinki/smbackend/commit/0b87d52f44d3ec7081238f55dd5787f469563020))

## [3.8.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.8.1...smbackend-v3.8.2) (2025-10-15)


### Dependencies

* Bump django from 5.1.12 to 5.2.7 ([33bbc79](https://github.com/City-of-Helsinki/smbackend/commit/33bbc79888fa51ddc581ff44cc46bb3b60825097))
* Upgrade packages, add hashes ([3d93344](https://github.com/City-of-Helsinki/smbackend/commit/3d933444d733115300bcb5076ea3263e7cf7e47d))

## [3.8.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.8.0...smbackend-v3.8.1) (2025-10-10)


### Bug Fixes

* Add missing cors headers for sentry ([2be7dfa](https://github.com/City-of-Helsinki/smbackend/commit/2be7dfa6f5f66620dc0b831a43edd5bfe3d04d0c))

## [3.8.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.7.1...smbackend-v3.8.0) (2025-10-09)


### Features

* **sentry:** Update sentry configuration ([f2ff4b9](https://github.com/City-of-Helsinki/smbackend/commit/f2ff4b9ad2f609e668bc7d3e6f3ce513aebdf71a))


### Dependencies

* Bump django from 5.1.12 to 5.1.13 ([eb96445](https://github.com/City-of-Helsinki/smbackend/commit/eb96445107e82b23993fea728e75ca25180c3200))
* Bump sentry-sdk from 2.16.0 to 2.39.0 ([5fc83d1](https://github.com/City-of-Helsinki/smbackend/commit/5fc83d11c29db9e301aeb765ae75cffe96b60066))

## [3.7.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.7.0...smbackend-v3.7.1) (2025-09-10)


### Dependencies

* Bump django from 5.1.11 to 5.1.12 ([f8e9411](https://github.com/City-of-Helsinki/smbackend/commit/f8e94115eecdeee10049db4206e6b4ef5597cb0f))

## [3.7.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.6.1...smbackend-v3.7.0) (2025-08-18)


### Features

* Combine school district update commands ([351a482](https://github.com/City-of-Helsinki/smbackend/commit/351a482c381e9c805627fe9c3b4100ba1051c5d0))
* Implement django-csp ([63cca17](https://github.com/City-of-Helsinki/smbackend/commit/63cca172020e655d0a93f4c22d0da421a09c732c))
* Picture url rewrite support and endpoints ([6b0f342](https://github.com/City-of-Helsinki/smbackend/commit/6b0f342b7816043f7a199b78f75ebaf185d713f4))


### Bug Fixes

* Retain earlier district data on importer error ([2e412a2](https://github.com/City-of-Helsinki/smbackend/commit/2e412a268d458a47bd4c8e818958551281c1d87d))
* Wrap preschool import in a transaction ([17c477f](https://github.com/City-of-Helsinki/smbackend/commit/17c477f5ed550edb52e7c7245a0abe934de0e8b1))


### Performance Improvements

* Optimize observation queries ([d85b84f](https://github.com/City-of-Helsinki/smbackend/commit/d85b84fd24dd0ab5144170cd394b25513bbe13ac))


### Dependencies

* Add django-csp ([013cf9d](https://github.com/City-of-Helsinki/smbackend/commit/013cf9d89f40eb0e3e3f61297aae31d5a44b5db0))

## [3.6.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.6.0...smbackend-v3.6.1) (2025-08-04)


### Dependencies

* Downgrade urllib3 ([c32464c](https://github.com/City-of-Helsinki/smbackend/commit/c32464ca106adde32b83d07afae49e7725e62779))

## [3.6.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.5.2...smbackend-v3.6.0) (2025-07-21)


### Features

* Adapt to new statistical districts API ([24c5564](https://github.com/City-of-Helsinki/smbackend/commit/24c55645b8f74ec45c7936e28c4b663e64a89a15))
* **division:** Set units to empty if no units are found ([3aade0e](https://github.com/City-of-Helsinki/smbackend/commit/3aade0eeb5a142ac1ecb2c77e2ef39c84a20fb14))
* Improve uWSGI options ([9355f55](https://github.com/City-of-Helsinki/smbackend/commit/9355f55774904ef86e5a2a12cfa6356ec4f45e73))


### Dependencies

* Add uwsgitop ([6f19156](https://github.com/City-of-Helsinki/smbackend/commit/6f19156f5d8bf0024951c0570fc6b80c0846aff4))
* Bump urllib3 from 1.26.20 to 2.5.0 ([4dd0c67](https://github.com/City-of-Helsinki/smbackend/commit/4dd0c67b35459b3afa61f424131dc27360186f14))

## [3.5.2](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.5.1...smbackend-v3.5.2) (2025-06-11)


### Dependencies

* Bump django from 5.1.10 to 5.1.11 ([4e1dfae](https://github.com/City-of-Helsinki/smbackend/commit/4e1dfae6f0ed18ddeef06f5e75d0a33ba498a49a))
* Bump requests from 2.32.3 to 2.32.4 ([ba08511](https://github.com/City-of-Helsinki/smbackend/commit/ba085119d781d41e5dc82ee5d4ea60b39433f590))

## [3.5.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.5.0...smbackend-v3.5.1) (2025-06-10)


### Dependencies

* Bump django from 5.1.9 to 5.1.10 ([dee55b6](https://github.com/City-of-Helsinki/smbackend/commit/dee55b61b5de84a7fa8776c90df8530f074d49a0))

## [3.5.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.4.1...smbackend-v3.5.0) (2025-05-20)


### Features

* Update accessibility rules for restaurants ([9f1e6d0](https://github.com/City-of-Helsinki/smbackend/commit/9f1e6d03e527048783fd2ea8aab0e50deefb07af))

## [3.4.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.4.0...smbackend-v3.4.1) (2025-05-14)


### Dependencies

* Bump django from 5.1.8 to 5.1.9 ([d60d989](https://github.com/City-of-Helsinki/smbackend/commit/d60d989e7b5a5f05482478d5e747f0bd3c4b2382))

## [3.4.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.3.1...smbackend-v3.4.0) (2025-04-28)


### Features

* **observations:** Add initial observable properties for sledding ([72bfe02](https://github.com/City-of-Helsinki/smbackend/commit/72bfe02b25fdbc8a071e78bba00535889525aa71))
* **observations:** Add new allowed value for swimming conditions ([4affe41](https://github.com/City-of-Helsinki/smbackend/commit/4affe41b06d8ca722b711a08646084c367863b0a))


### Dependencies

* Bump django from 5.1.7 to 5.1.8 ([a8bb3df](https://github.com/City-of-Helsinki/smbackend/commit/a8bb3dfb9ff7d27d2713ab2836dbb7af69d643f1))

## [3.3.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.3.0...smbackend-v3.3.1) (2025-03-07)


### Dependencies

* Bump cryptography from 43.0.1 to 44.0.1 ([8babaa4](https://github.com/City-of-Helsinki/smbackend/commit/8babaa4106fe9e921ddd2dcf09235ba8264d9751))
* Bump django from 5.1.5 to 5.1.7 ([d007222](https://github.com/City-of-Helsinki/smbackend/commit/d007222a87596cb820f07ce4378833296f09d7d8))

## [3.3.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.2.0...smbackend-v3.3.0) (2025-02-12)


### Features

* **school:** Import school districts without units ([be5f514](https://github.com/City-of-Helsinki/smbackend/commit/be5f5142a61892ecf43b1f859b4dd17f82745169))
* **school:** Run school district import inside a transaction ([6e131a4](https://github.com/City-of-Helsinki/smbackend/commit/6e131a48a06570fc91503ca812485fcd4609127b))

## [3.2.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.1.0...smbackend-v3.2.0) (2025-02-11)


### Features

* Switch to City of Helsinki's UBI GDAL image ([f17857f](https://github.com/City-of-Helsinki/smbackend/commit/f17857f902aa2ecdd13a0bd10d8e78fd2f6effb0))


### Bug Fixes

* Remove default value for secret key ([58aba58](https://github.com/City-of-Helsinki/smbackend/commit/58aba5874d3712a5b6b2a65a0ebb78358da24aa2))

## [3.1.0](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.0.1...smbackend-v3.1.0) (2025-02-05)


### Features

* Use database password if present in env ([#284](https://github.com/City-of-Helsinki/smbackend/issues/284)) ([3eb710e](https://github.com/City-of-Helsinki/smbackend/commit/3eb710ef9d19fa33ec0d4e95adefa07ea7dfb05d))


### Bug Fixes

* **import:** Skip broken divisions in school district import ([bbb9cc3](https://github.com/City-of-Helsinki/smbackend/commit/bbb9cc37f5f7ee1762327cd54569c24abf471cdb))

## [3.0.1](https://github.com/City-of-Helsinki/smbackend/compare/smbackend-v3.0.0...smbackend-v3.0.1) (2025-01-29)


### Bug Fixes

* **search:** Rework search query building ([b3e70c4](https://github.com/City-of-Helsinki/smbackend/commit/b3e70c40d87d9b83d34b50c1755826ff1f88a00b))


### Dependencies

* Split dev requirements from requirements.in ([b957191](https://github.com/City-of-Helsinki/smbackend/commit/b95719164bc91385660fd6fd4df8c92942e0901c))

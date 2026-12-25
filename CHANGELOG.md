# Changelog

## [0.2.1](https://github.com/georgeguimaraes/otera/compare/v0.2.0...v0.2.1) (2026-12-25)


### Bug Fixes

* compare the errno of a math range error, not libc's wording ([5e7150c](https://github.com/georgeguimaraes/otera/commit/5e7150cc2920d43b1f65fc724efad331b8cfa616))


### Miscellaneous

* **ci:** Publish to Hex with a workload identity instead of an API key ([0f7aaa6](https://github.com/georgeguimaraes/otera/commit/0f7aaa62ac3ed2b928e8733756786080a2ffdc24))
* **deps:** Bump all dependencies ([ca476ae](https://github.com/georgeguimaraes/otera/commit/ca476aede1049c193c6b22964955579ee590c42c))
* **deps:** Bump amannn/action-semantic-pull-request ([#19](https://github.com/georgeguimaraes/otera/issues/19)) ([ec7fc38](https://github.com/georgeguimaraes/otera/commit/ec7fc3839d7bb347ee11040b43813bd51e094a60))
* **deps:** Bump astral-sh/setup-uv from 10.3.0 to 10.3.2 ([#3](https://github.com/georgeguimaraes/otera/issues/3)) ([16c0af7](https://github.com/georgeguimaraes/otera/commit/16c0af736e81bd8e60074197523a2345fd24f9f9))
* **deps:** Bump georgeguimaraes/workflows/.github/workflows/on-release-published.yml ([#21](https://github.com/georgeguimaraes/otera/issues/21)) ([830754a](https://github.com/georgeguimaraes/otera/commit/830754aa54f09c499795c28cc2e383277373e817))
* **deps:** Bump peter-evans/create-pull-request from 8.1.1 to 8.1.3 ([#13](https://github.com/georgeguimaraes/otera/issues/13)) ([e735f1a](https://github.com/georgeguimaraes/otera/commit/e735f1a818ee500a9fe79d7522cd21a62a95835c))
* **deps:** Update dependencies ([6f73a52](https://github.com/georgeguimaraes/otera/commit/6f73a523453737654f879877be04ded8709e18b6))

## [0.2.0](https://github.com/georgeguimaraes/otera/compare/v0.1.0...v0.2.0) (2026-10-20)


### Features

* Add a template cache across renders ([fe549c9](https://github.com/georgeguimaraes/otera/commit/fe549c985fcaba9bc85da2533494e5a511eb6625))
* Add autoescape and the Markup type of markupsafe ([22c67f9](https://github.com/georgeguimaraes/otera/commit/22c67f9af1984fba4405db72c6a46b9ae7eeef04))
* Add template inheritance, includes, imports and loaders ([8cf7390](https://github.com/georgeguimaraes/otera/commit/8cf7390c887c21fe3637599b371b4f04e2e559e1))
* Add the auto_reload option of Otera.Cache ([81f6aaf](https://github.com/georgeguimaraes/otera/commit/81f6aafdbc344fd47c61096ca6059d2e0e20308d))
* Add the range object and single-pass generators ([18ead38](https://github.com/georgeguimaraes/otera/commit/18ead3853deeaac81406013bc2d36138166ff762))
* Add the urlize filter ([c1c1cb7](https://github.com/georgeguimaraes/otera/commit/c1c1cb744742d26b361fcd20245dcab2ffcf9af4))
* Give macros the scopes of Jinja2 closures ([903548c](https://github.com/georgeguimaraes/otera/commit/903548cf07c8637a99a1fc16d018c4c6745e4a64))
* Give runtime errors the line of the template ([1a88865](https://github.com/georgeguimaraes/otera/commit/1a8886527f1f5122de06ee1d18561e049ba53f7b))


### Bug Fixes

* Add str.maketrans ([9adf212](https://github.com/georgeguimaraes/otera/commit/9adf2121cf1ccea82e92f1066f425cc8d1637baf))
* Bind the arguments of Markup methods like Python functions ([1381567](https://github.com/georgeguimaraes/otera/commit/138156773ffa6cb99645a78e16388436e5a33e0c))
* Make generators lazy like Python generators ([6ffe9f6](https://github.com/georgeguimaraes/otera/commit/6ffe9f60f584cab1e00d604530e53f16de1ca475))
* Match Jinja2 in the cases that the verifier of milestone 2 found ([2982d21](https://github.com/georgeguimaraes/otera/commit/2982d21c37578f7174fd4f9648a675aa2fa3cd2d))


### Miscellaneous

* **ci:** Pin georgeguimaraes/workflows to v1.0.1 ([65d6507](https://github.com/georgeguimaraes/otera/commit/65d6507365819c9e15041decbc996e6a75cc9b87))
* **ci:** Pin GitHub Actions to commit SHAs ([083e20d](https://github.com/georgeguimaraes/otera/commit/083e20dc4373149d09f233d2b9a9b9ebec7d2ba6))
* Release 0.2.0 ([b13450d](https://github.com/georgeguimaraes/otera/commit/b13450d17d221fbeca8f998b63ebb5a48dfa1c72))


### Documentation

* Give the Hex dependency in the README ([6272817](https://github.com/georgeguimaraes/otera/commit/6272817323b9964a06fc2065837bf7cd551920cd))
* List the filter block result and urlize as known differences ([e3368bf](https://github.com/georgeguimaraes/otera/commit/e3368bfbd1a562d3e6bf829efdbbda5a1c7845ca))


### Performance Improvements

* Keep only the scopes that a closure can read in Otera.State ([5b56897](https://github.com/georgeguimaraes/otera/commit/5b56897e6d4b9323dcc8c8a82f8d4952454c4ea5))

## [0.1.0](https://github.com/georgeguimaraes/otera/compare/v0.1.0...v0.1.0) (2026-10-20)


### Features

* Add the Python data model for template values ([d5a578c](https://github.com/georgeguimaraes/otera/commit/d5a578ccbd875cd48d039d493d25d36878963b52))
* Add the remaining builtins of Jinja2 and the Python details they need ([5ecb8f4](https://github.com/georgeguimaraes/otera/commit/5ecb8f415702dacdd79831ab72c76f6d39359a58))
* Add the string methods istitle, isidentifier, isprintable and format_map ([b9262de](https://github.com/georgeguimaraes/otera/commit/b9262de1b3d1e3a2dbfbb0f1666bf9173d007ab5))
* Fix the time of strftime_now with ChatTemplate.options/1 ([dbab505](https://github.com/georgeguimaraes/otera/commit/dbab505a88b75bf891a06a8c76b2573875566b8f))
* Parse and render Jinja templates ([f264959](https://github.com/georgeguimaraes/otera/commit/f264959cd7a5b2498b79efbdeb1e2d6370e10083))
* Render chat templates like transformers ([e5f11e3](https://github.com/georgeguimaraes/otera/commit/e5f11e3bdf470efa8b366ce7b059680e26e29218))
* Tokenize templates like the Jinja2 lexer ([a2c79d8](https://github.com/georgeguimaraes/otera/commit/a2c79d889b98261db8920df653c25bd2e432d532))


### Bug Fixes

* Give the argument errors of Python and the final sigma of swapcase ([5ed37a2](https://github.com/georgeguimaraes/otera/commit/5ed37a2a90b037ff8c9d33f58818365ec8235945))
* Match Python Jinja2 in the cases that a differential check found ([d2b6eae](https://github.com/georgeguimaraes/otera/commit/d2b6eae0f1825cbd876e4482059d29973a17f8cb))
* Take the Unicode properties from Python, not from OTP 29 ([73dfc93](https://github.com/georgeguimaraes/otera/commit/73dfc93e665ffedaba83c04684acff20f2b9784c))


### Miscellaneous

* Create the Otera project ([f6ad0ed](https://github.com/georgeguimaraes/otera/commit/f6ad0ed72335bf1b509508b1d84e857ef5011f5b))
* Release 0.1.0 ([2c10f58](https://github.com/georgeguimaraes/otera/commit/2c10f58b85131401af615ae43a0df4e1095813d7))


### Documentation

* Complete the list of known differences from Python ([5995166](https://github.com/georgeguimaraes/otera/commit/59951665b164d96ecad5f624a04cd157e161d11c))
* Describe the API, chat templates and key order in the README ([f9f37f9](https://github.com/georgeguimaraes/otera/commit/f9f37f9fab6d50f7ba95210db6bf78c49cb6d419))
* Explain the name with the pun of Jinja ([086ecfa](https://github.com/georgeguimaraes/otera/commit/086ecfa86392a080fdeec6b70be32f6cb3e89391))
* List the features that Otera does not support yet ([73a8f92](https://github.com/georgeguimaraes/otera/commit/73a8f92be1a4895b4dc636164f9e1eaac231d09d))
* Put the Japanese name in the README title ([513f79a](https://github.com/georgeguimaraes/otera/commit/513f79aef9ac2b679d5f7017dc02ad18ebd8687b))
* Say that Jinja is a Shinto shrine and Otera is a Buddhist temple ([9766b3e](https://github.com/georgeguimaraes/otera/commit/9766b3e6660a17315c5cc25c855355373e937f4d))


### Tests

* Compare the core semantics with Python Jinja2 ([5ef9139](https://github.com/georgeguimaraes/otera/commit/5ef9139b4f60cbb5a1113451ef3973c7b8914e47))
* Keep the cases of the differential check in the test corpus ([196e9d7](https://github.com/georgeguimaraes/otera/commit/196e9d73b0729342363db76e1fda6c169066dbff))


### Build System

* Pin the Python reference in a uv project ([4e86dad](https://github.com/georgeguimaraes/otera/commit/4e86dad6d71c4d52d3ec7ce94f31b8332fb6850d))


### Continuous Integration

* Add the CI and release toolkit ([2c4a35e](https://github.com/georgeguimaraes/otera/commit/2c4a35e650a88533888c707dc5fe79f45da219bf))
* Check the HTML entity table with the Python reference ([813b0b0](https://github.com/georgeguimaraes/otera/commit/813b0b0dc07aae641b3d1556e861eb31a9723b70))
* Track Jinja2, transformers and the Hub corpus ([415e6a7](https://github.com/georgeguimaraes/otera/commit/415e6a7b9b37f04f75cf261e8663db8a45156fb0))

# Changelog

## 0.1.0 (2026-12-29)


### Features

* add dependency-free WHATWG URL parser ([709c0fb](https://github.com/lucid-softworks/url/commit/709c0fb86f38828af7755688a85caad3e505eae4))


### Bug Fixes

* make Ada validation reproducible ([4f3866d](https://github.com/lucid-softworks/url/commit/4f3866d1f6db6c7aac4ff4ab5935c1d9f6c0f392))
* make direct parsing paths agree with the general parser ([#8](https://github.com/lucid-softworks/url/issues/8)) ([9f49d05](https://github.com/lucid-softworks/url/commit/9f49d05aa0431d2f47b0b2f88c95274811099515))


### Performance Improvements

* accelerate canonical path scanning ([7580696](https://github.com/lucid-softworks/url/commit/758069659b11a728cf6fe80b9bf347d3e611f8d9))
* accelerate URL normalization ([7eca18d](https://github.com/lucid-softworks/url/commit/7eca18d264b453c6c726b96b545391ac1086af3c))
* accelerate URL setters and refresh Ada compatibility ([#7](https://github.com/lucid-softworks/url/issues/7)) ([e18feb9](https://github.com/lucid-softworks/url/commit/e18feb937d2acf6c1d5b964219d655662a5c92e6))
* accelerate URL validation and parsing ([725270f](https://github.com/lucid-softworks/url/commit/725270f863acec096656fba79d991d572f6f68a1))
* optimize Unicode and IDNA processing ([c14045c](https://github.com/lucid-softworks/url/commit/c14045cf3f2059c320e33e066934406c5759c0d5))
* outperform Ada v4 on common URL workloads ([0e0f3c0](https://github.com/lucid-softworks/url/commit/0e0f3c0cbb7ef6329f65f5dc45649eb32d650c47))
* reduce canonical URL scan tails ([322ac71](https://github.com/lucid-softworks/url/commit/322ac718e1b7e147bb6c53b1281e0196b239552d))

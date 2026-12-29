Last updated: 2026-12-05

# مكتبة json_spec للغة APL

مكتبة jsonspec للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `jsonspec`.

## التثبيت

```
عمار مكتبة تحميل json_spec
```

أو من داخل مشروعك:

```apl
استورد jsonspec
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `jsonspec`، فلازم تكون متسطبة:

```
pip install json-spec
```

## الكلمات اللي بتضيفها

**212 عنصراً عربياً** (الدوال: 212، الثوابت: 0).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `جسونسبيك_بوينتير_باسيس_بوينتير` | `jsonspec.pointer.bases.Pointer` | دالة |
| `جسونسبيك_بوينتير_باسيس_بوينتير_بارس` | `jsonspec.pointer.bases.Pointer.parse` | دالة |
| `جسونسبيك_بوينتير_باسيس_بوينتير_توكين` | `jsonspec.pointer.bases.PointerToken` | دالة |
| `جسونسبيك_بوينتير_باسيس_بوينتير_توكين_يكستراكت` | `jsonspec.pointer.bases.PointerToken.extract` | دالة |
| `جسونسبيك_بوينتير_باسيس_بوينتير_يكستراكت` | `jsonspec.pointer.bases.Pointer.extract` | دالة |
| `جسونسبيك_بوينتير_باسيس_تشيلد_توكين` | `jsonspec.pointer.bases.ChildToken` | دالة |
| `جسونسبيك_بوينتير_باسيس_تشيلد_توكين_يكستراكت` | `jsonspec.pointer.bases.ChildToken.extract` | دالة |
| `جسونسبيك_بوينتير_باسيس_تشيلد_توكين_يكستراكت_تسلسل` | `jsonspec.pointer.bases.ChildToken.extract_sequence` | دالة |
| `جسونسبيك_بوينتير_باسيس_تشيلد_توكين_يكستراكت_مابينج` | `jsonspec.pointer.bases.ChildToken.extract_mapping` | دالة |
| `جسونسبيك_بوينتير_باسيس_دوكومينت_بوينتير` | `jsonspec.pointer.bases.DocumentPointer` | دالة |
| `جسونسبيك_بوينتير_باسيس_دوكومينت_بوينتير_هل_ينير` | `jsonspec.pointer.bases.DocumentPointer.is_inner` | دالة |
| `جسونسبيك_بوينتير_باسيس_دوكومينت_بوينتير_يكستراكت` | `jsonspec.pointer.bases.DocumentPointer.extract` | دالة |
| `جسونسبيك_بوينتير_باسيس_دوكومينت_بوينتير_يندسويث` | `jsonspec.pointer.bases.DocumentPointer.endswith` | دالة |
| `جسونسبيك_بوينتير_باسيس_ستاجيس_توكين` | `jsonspec.pointer.bases.StagesToken` | دالة |
| `جسونسبيك_بوينتير_باسيس_ستاجيس_توكين_يكستراكت` | `jsonspec.pointer.bases.StagesToken.extract` | دالة |
| `جسونسبيك_بوينتير_ستاجيس_ستاج` | `jsonspec.pointer.stages.stage` | دالة |
| `جسونسبيك_بوينتير_ستاجيس_ستاجيد` | `jsonspec.pointer.stages.Staged` | دالة |
| `جسونسبيك_بوينتير_يكستراكت` | `jsonspec.pointer.extract` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_آخر_يليمينت` | `jsonspec.pointer.exceptions.LastElement` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_اوت_من_باوندس` | `jsonspec.pointer.exceptions.OutOfBounds` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_اوت_من_مدى` | `jsonspec.pointer.exceptions.OutOfRange` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_بارس_خطأ` | `jsonspec.pointer.exceptions.ParseError` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_ريف_خطأ` | `jsonspec.pointer.exceptions.RefError` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_ورونج_نوع` | `jsonspec.pointer.exceptions.WrongType` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_ونستاجيد_خطأ` | `jsonspec.pointer.exceptions.UnstagedError` | دالة |
| `جسونسبيك_بوينتير_يكسيبتيونس_يكستراكت_خطأ` | `jsonspec.pointer.exceptions.ExtractError` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_بروفيدير` | `jsonspec.reference.bases.Provider` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_ريجيستري` | `jsonspec.reference.bases.Registry` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_ريجيستري_بروتوتيب` | `jsonspec.reference.bases.Registry.prototype` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_ريجيستري_ريسولف` | `jsonspec.reference.bases.Registry.resolve` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_لوكال_ريجيستري` | `jsonspec.reference.bases.LocalRegistry` | دالة |
| `جسونسبيك_ريفيرينك_باسيس_لوكال_ريجيستري_بروتوتيب` | `jsonspec.reference.bases.LocalRegistry.prototype` | دالة |
| `جسونسبيك_ريفيرينك_بروفيديرس_بروكسي_بروفيدير` | `jsonspec.reference.providers.ProxyProvider` | دالة |
| `جسونسبيك_ريفيرينك_بروفيديرس_بكج_بروفيدير` | `jsonspec.reference.providers.PkgProvider` | دالة |
| `جسونسبيك_ريفيرينك_بروفيديرس_بكج_بروفيدير_حمّل` | `jsonspec.reference.providers.PkgProvider.load` | دالة |
| `جسونسبيك_ريفيرينك_بروفيديرس_سبيك_بروفيدير` | `jsonspec.reference.providers.SpecProvider` | دالة |
| `جسونسبيك_ريفيرينك_بروفيديرس_فيليسيستيم_بروفيدير` | `jsonspec.reference.providers.FilesystemProvider` | دالة |
| `جسونسبيك_ريفيرينك_ريسولف` | `jsonspec.reference.resolve` | دالة |
| `جسونسبيك_ريفيرينك_وتيل_ريف` | `jsonspec.reference.util.ref` | دالة |
| `جسونسبيك_ريفيرينك_يكسيبتيونس_فوربيدين` | `jsonspec.reference.exceptions.Forbidden` | دالة |
| `جسونسبيك_ريفيرينك_يكسيبتيونس_نوت_فاوند` | `jsonspec.reference.exceptions.NotFound` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_ريفيرينك_فاليداتور` | `jsonspec.validators.bases.ReferenceValidator` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_ريفيرينك_فاليداتور_فاليدات` | `jsonspec.validators.bases.ReferenceValidator.validate` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_ريفيرينك_فاليداتور_هل_وبتيونال` | `jsonspec.validators.bases.ReferenceValidator.is_optional` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_ريفيرينك_فاليداتور_يملك_افتراضي` | `jsonspec.validators.bases.ReferenceValidator.has_default` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_فاليداتور` | `jsonspec.validators.bases.Validator` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_فاليداتور_فاليدات` | `jsonspec.validators.bases.Validator.validate` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_فاليداتور_هل_وبتيونال` | `jsonspec.validators.bases.Validator.is_optional` | دالة |
| `جسونسبيك_فاليداتورس_باسيس_فاليداتور_يملك_افتراضي` | `jsonspec.validators.bases.Validator.has_default` | دالة |
| `جسونسبيك_فاليداتورس_بوينتير_وتيل_بوينتير_اربط` | `jsonspec.validators.pointer_util.pointer_join` | دالة |
| `جسونسبيك_فاليداتورس_حمّل` | `jsonspec.validators.load` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور` | `jsonspec.validators.draft03.Draft03Validator` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات` | `jsonspec.validators.draft03.Draft03Validator.validate` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_أدنى_طول` | `jsonspec.validators.draft03.Draft03Validator.validate_min_length` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_أدنى_عناصر` | `jsonspec.validators.draft03.Draft03Validator.validate_min_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_أقصى_طول` | `jsonspec.validators.draft03.Draft03Validator.validate_max_length` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_أقصى_عناصر` | `jsonspec.validators.draft03.Draft03Validator.validate_max_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_باتيرن` | `jsonspec.validators.draft03.Draft03Validator.validate_pattern` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_بروبيرتيس` | `jsonspec.validators.draft03.Draft03Validator.validate_properties` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_ديبيندينسيس` | `jsonspec.validators.draft03.Draft03Validator.validate_dependencies` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_ديسالو` | `jsonspec.validators.draft03.Draft03Validator.validate_disallow` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_ديفيسيبل_حسب` | `jsonspec.validators.draft03.Draft03Validator.validate_divisible_by` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_عناصر` | `jsonspec.validators.draft03.Draft03Validator.validate_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_فريد_عناصر` | `jsonspec.validators.draft03.Draft03Validator.validate_unique_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_فورمات` | `jsonspec.validators.draft03.Draft03Validator.validate_format` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_ماكسيموم` | `jsonspec.validators.draft03.Draft03Validator.validate_maximum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_مينيموم` | `jsonspec.validators.draft03.Draft03Validator.validate_minimum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_نوع` | `jsonspec.validators.draft03.Draft03Validator.validate_type` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_يكستيندس` | `jsonspec.validators.draft03.Draft03Validator.validate_extends` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فاليدات_ينوم` | `jsonspec.validators.draft03.Draft03Validator.validate_enum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_فيل` | `jsonspec.validators.draft03.Draft03Validator.fail` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_كاتش_فيل` | `jsonspec.validators.draft03.Draft03Validator.catch_fail` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_اري` | `jsonspec.validators.draft03.Draft03Validator.is_array` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_بولين` | `jsonspec.validators.draft03.Draft03Validator.is_boolean` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_رقم` | `jsonspec.validators.draft03.Draft03Validator.is_number` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_نص` | `jsonspec.validators.draft03.Draft03Validator.is_string` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_نول` | `jsonspec.validators.draft03.Draft03Validator.is_null` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_وبتيونال` | `jsonspec.validators.draft03.Draft03Validator.is_optional` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_وبجيكت` | `jsonspec.validators.draft03.Draft03Validator.is_object` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_هل_ينتيجير` | `jsonspec.validators.draft03.Draft03Validator.is_integer` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_درافت_03_فاليداتور_يملك_افتراضي` | `jsonspec.validators.draft03.Draft03Validator.has_default` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_فيل_كاتشير` | `jsonspec.validators.draft03.FailCatcher` | دالة |
| `جسونسبيك_فاليداتورس_درافت_03_كومبيل` | `jsonspec.validators.draft03.compile` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور` | `jsonspec.validators.draft04.Draft04Validator` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات` | `jsonspec.validators.draft04.Draft04Validator.validate` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أدنى_بروبيرتيس` | `jsonspec.validators.draft04.Draft04Validator.validate_min_properties` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أدنى_طول` | `jsonspec.validators.draft04.Draft04Validator.validate_min_length` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أدنى_عناصر` | `jsonspec.validators.draft04.Draft04Validator.validate_min_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أقصى_بروبيرتيس` | `jsonspec.validators.draft04.Draft04Validator.validate_max_properties` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أقصى_طول` | `jsonspec.validators.draft04.Draft04Validator.validate_max_length` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أقصى_عناصر` | `jsonspec.validators.draft04.Draft04Validator.validate_max_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_أي_من` | `jsonspec.validators.draft04.Draft04Validator.validate_any_of` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_افتراضي_بروبيرتيس` | `jsonspec.validators.draft04.Draft04Validator.validate_default_properties` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_باتيرن` | `jsonspec.validators.draft04.Draft04Validator.validate_pattern` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_بروبيرتيس` | `jsonspec.validators.draft04.Draft04Validator.validate_properties` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_ديبيندينسيس` | `jsonspec.validators.draft04.Draft04Validator.validate_dependencies` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_ريكويريد` | `jsonspec.validators.draft04.Draft04Validator.validate_required` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_عناصر` | `jsonspec.validators.draft04.Draft04Validator.validate_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_فريد_عناصر` | `jsonspec.validators.draft04.Draft04Validator.validate_unique_items` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_فورمات` | `jsonspec.validators.draft04.Draft04Validator.validate_format` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_كل_من` | `jsonspec.validators.draft04.Draft04Validator.validate_all_of` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_ماكسيموم` | `jsonspec.validators.draft04.Draft04Validator.validate_maximum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_مولتيبل_من` | `jsonspec.validators.draft04.Draft04Validator.validate_multiple_of` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_مينيموم` | `jsonspec.validators.draft04.Draft04Validator.validate_minimum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_نوت` | `jsonspec.validators.draft04.Draft04Validator.validate_not` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_نوع` | `jsonspec.validators.draft04.Draft04Validator.validate_type` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_واحد_من` | `jsonspec.validators.draft04.Draft04Validator.validate_one_of` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فاليدات_ينوم` | `jsonspec.validators.draft04.Draft04Validator.validate_enum` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_فيل` | `jsonspec.validators.draft04.Draft04Validator.fail` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_كاتش_فيل` | `jsonspec.validators.draft04.Draft04Validator.catch_fail` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_اري` | `jsonspec.validators.draft04.Draft04Validator.is_array` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_بولين` | `jsonspec.validators.draft04.Draft04Validator.is_boolean` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_رقم` | `jsonspec.validators.draft04.Draft04Validator.is_number` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_نص` | `jsonspec.validators.draft04.Draft04Validator.is_string` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_وبتيونال` | `jsonspec.validators.draft04.Draft04Validator.is_optional` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_وبجيكت` | `jsonspec.validators.draft04.Draft04Validator.is_object` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_هل_ينتيجير` | `jsonspec.validators.draft04.Draft04Validator.is_integer` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_درافت_04_فاليداتور_يملك_افتراضي` | `jsonspec.validators.draft04.Draft04Validator.has_default` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_فيل_كاتشير` | `jsonspec.validators.draft04.FailCatcher` | دالة |
| `جسونسبيك_فاليداتورس_درافت_04_كومبيل` | `jsonspec.validators.draft04.compile` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_ريجيستير` | `jsonspec.validators.factorize.register` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_فاكتوري` | `jsonspec.validators.factorize.Factory` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_فاكتوري_ريجيستير` | `jsonspec.validators.factorize.Factory.register` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_فاكتوري_لوكال` | `jsonspec.validators.factorize.Factory.local` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_كونتيكست` | `jsonspec.validators.factorize.Context` | دالة |
| `جسونسبيك_فاليداتورس_فاكتوريز_كونتيكست_ريسولف` | `jsonspec.validators.factorize.Context.resolve` | دالة |
| `جسونسبيك_فاليداتورس_فورماتس_ريجيستير` | `jsonspec.validators.formats.register` | دالة |
| `جسونسبيك_فاليداتورس_فورماتس_فورمات_ريجيستري` | `jsonspec.validators.formats.FormatRegistry` | دالة |
| `جسونسبيك_فاليداتورس_فورماتس_فورمات_ريجيستري_حمّل` | `jsonspec.validators.formats.FormatRegistry.load` | دالة |
| `جسونسبيك_فاليداتورس_فورماتس_فورمات_ريجيستري_ريجيستير` | `jsonspec.validators.formats.FormatRegistry.register` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_رفك_3339_إلى_تاريخ_ووقت` | `jsonspec.validators.util.rfc3339_to_datetime` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_رفك_3339_تاريخ_ووقت` | `jsonspec.validators.util.validate_rfc3339_datetime` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_ريجيكس` | `jsonspec.validators.util.validate_regex` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_كس_كولور` | `jsonspec.validators.util.validate_css_color` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_هوستنام` | `jsonspec.validators.util.validate_hostname` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_وتك_تاريخ` | `jsonspec.validators.util.validate_utc_date` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_وتك_تاريخ_ووقت` | `jsonspec.validators.util.validate_utc_datetime` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_وتك_ميليسيك` | `jsonspec.validators.util.validate_utc_millisec` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_وتك_وقت` | `jsonspec.validators.util.validate_utc_time` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_وري` | `jsonspec.validators.util.validate_uri` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_يبف_4` | `jsonspec.validators.util.validate_ipv4` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_يبف_6` | `jsonspec.validators.util.validate_ipv6` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_فاليدات_يميل` | `jsonspec.validators.util.validate_email` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_وفسيت` | `jsonspec.validators.util.offset` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_وفسيت_تزنام` | `jsonspec.validators.util.offset.tzname` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_وفسيت_وتكوفسيت` | `jsonspec.validators.util.offset.utcoffset` | دالة |
| `جسونسبيك_فاليداتورس_وتيل_ونكاميل` | `jsonspec.validators.util.uncamel` | دالة |
| `جسونسبيك_فاليداتورس_يكسيبتيونس_ريفيرينك_خطأ` | `jsonspec.validators.exceptions.ReferenceError` | دالة |
| `جسونسبيك_فاليداتورس_يكسيبتيونس_سطّح` | `jsonspec.validators.exceptions.flatten` | دالة |
| `جسونسبيك_فاليداتورس_يكسيبتيونس_فاليداتيون_خطأ` | `jsonspec.validators.exceptions.ValidationError` | دالة |
| `جسونسبيك_فاليداتورس_يكسيبتيونس_فاليداتيون_خطأ_سطّح` | `jsonspec.validators.exceptions.ValidationError.flatten` | دالة |
| `جسونسبيك_فاليداتورس_يكسيبتيونس_كومبيلاتيون_خطأ` | `jsonspec.validators.exceptions.CompilationError` | دالة |
| `جسونسبيك_كلي_JSON_ستروكت` | `jsonspec.cli.JSONStruct` | دالة |
| `جسونسبيك_كلي_JSON_ملف` | `jsonspec.cli.JSONFile` | دالة |
| `جسونسبيك_كلي_أضف_كوماند` | `jsonspec.cli.AddCommand` | دالة |
| `جسونسبيك_كلي_أضف_كوماند_ارجومينتس` | `jsonspec.cli.AddCommand.arguments` | دالة |
| `جسونسبيك_كلي_أضف_كوماند_شغّل` | `jsonspec.cli.AddCommand.run` | دالة |
| `جسونسبيك_كلي_احذف_كوماند` | `jsonspec.cli.RemoveCommand` | دالة |
| `جسونسبيك_كلي_احذف_كوماند_ارجومينتس` | `jsonspec.cli.RemoveCommand.arguments` | دالة |
| `جسونسبيك_كلي_احذف_كوماند_شغّل` | `jsonspec.cli.RemoveCommand.run` | دالة |
| `جسونسبيك_كلي_انسخ_كوماند` | `jsonspec.cli.CopyCommand` | دالة |
| `جسونسبيك_كلي_انسخ_كوماند_ارجومينتس` | `jsonspec.cli.CopyCommand.arguments` | دالة |
| `جسونسبيك_كلي_انسخ_كوماند_شغّل` | `jsonspec.cli.CopyCommand.run` | دالة |
| `جسونسبيك_كلي_بارس_بوينتير` | `jsonspec.cli.parse_pointer` | دالة |
| `جسونسبيك_كلي_بارس_تارجيت` | `jsonspec.cli.parse_target` | دالة |
| `جسونسبيك_كلي_بارس_دوكومينت` | `jsonspec.cli.parse_document` | دالة |
| `جسونسبيك_كلي_بارس_ستشيما` | `jsonspec.cli.parse_schema` | دالة |
| `جسونسبيك_كلي_بارس_فراجمينت` | `jsonspec.cli.parse_fragment` | دالة |
| `جسونسبيك_كلي_بوينتير_ارجومينتس` | `jsonspec.cli.pointer_arguments` | دالة |
| `جسونسبيك_كلي_تارجيت_ارجومينتس` | `jsonspec.cli.target_arguments` | دالة |
| `جسونسبيك_كلي_تشيك_كوماند` | `jsonspec.cli.CheckCommand` | دالة |
| `جسونسبيك_كلي_تشيك_كوماند_ارجومينتس` | `jsonspec.cli.CheckCommand.arguments` | دالة |
| `جسونسبيك_كلي_تشيك_كوماند_شغّل` | `jsonspec.cli.CheckCommand.run` | دالة |
| `جسونسبيك_كلي_جلب_بارسير` | `jsonspec.cli.get_parser` | دالة |
| `جسونسبيك_كلي_دوكومينت_ارجومينتس` | `jsonspec.cli.document_arguments` | دالة |
| `جسونسبيك_كلي_ديسابل_تسجيل` | `jsonspec.cli.disable_logging` | دالة |
| `جسونسبيك_كلي_ريبلاك_كوماند` | `jsonspec.cli.ReplaceCommand` | دالة |
| `جسونسبيك_كلي_ريبلاك_كوماند_ارجومينتس` | `jsonspec.cli.ReplaceCommand.arguments` | دالة |
| `جسونسبيك_كلي_ريبلاك_كوماند_شغّل` | `jsonspec.cli.ReplaceCommand.run` | دالة |
| `جسونسبيك_كلي_ستشيما_ارجومينتس` | `jsonspec.cli.schema_arguments` | دالة |
| `جسونسبيك_كلي_فاليدات_كوماند` | `jsonspec.cli.ValidateCommand` | دالة |
| `جسونسبيك_كلي_فاليدات_كوماند_ارجومينتس` | `jsonspec.cli.ValidateCommand.arguments` | دالة |
| `جسونسبيك_كلي_فاليدات_كوماند_شغّل` | `jsonspec.cli.ValidateCommand.run` | دالة |
| `جسونسبيك_كلي_فراجمينت_ارجومينتس` | `jsonspec.cli.fragment_arguments` | دالة |
| `جسونسبيك_كلي_فورمات_اوتبوت` | `jsonspec.cli.format_output` | دالة |
| `جسونسبيك_كلي_كوماند` | `jsonspec.cli.Command` | دالة |
| `جسونسبيك_كلي_كوماند_ارجومينتس` | `jsonspec.cli.Command.arguments` | دالة |
| `جسونسبيك_كلي_كوماند_بارس_ارجس` | `jsonspec.cli.Command.parse_args` | دالة |
| `جسونسبيك_كلي_كوماند_شغّل` | `jsonspec.cli.Command.run` | دالة |
| `جسونسبيك_كلي_موف_كوماند` | `jsonspec.cli.MoveCommand` | دالة |
| `جسونسبيك_كلي_موف_كوماند_ارجومينتس` | `jsonspec.cli.MoveCommand.arguments` | دالة |
| `جسونسبيك_كلي_موف_كوماند_شغّل` | `jsonspec.cli.MoveCommand.run` | دالة |
| `جسونسبيك_كلي_مين` | `jsonspec.cli.main` | دالة |
| `جسونسبيك_كلي_يكستراكت_كوماند` | `jsonspec.cli.ExtractCommand` | دالة |
| `جسونسبيك_كلي_يكستراكت_كوماند_ارجومينتس` | `jsonspec.cli.ExtractCommand.arguments` | دالة |
| `جسونسبيك_كلي_يكستراكت_كوماند_شغّل` | `jsonspec.cli.ExtractCommand.run` | دالة |
| `جسونسبيك_كلي_يندينتاتيون_ارجومينتس` | `jsonspec.cli.indentation_arguments` | دالة |
| `جسونسبيك_وبيراتيونس_أضف` | `jsonspec.operations.add` | دالة |
| `جسونسبيك_وبيراتيونس_احذف` | `jsonspec.operations.remove` | دالة |
| `جسونسبيك_وبيراتيونس_انسخ` | `jsonspec.operations.copy` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت` | `jsonspec.operations.bases.Target` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_أضف` | `jsonspec.operations.bases.Target.add` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_احذف` | `jsonspec.operations.bases.Target.remove` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_انسخ` | `jsonspec.operations.bases.Target.copy` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_تشيك` | `jsonspec.operations.bases.Target.check` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_ريبلاك` | `jsonspec.operations.bases.Target.replace` | دالة |
| `جسونسبيك_وبيراتيونس_باسيس_تارجيت_موف` | `jsonspec.operations.bases.Target.move` | دالة |
| `جسونسبيك_وبيراتيونس_تشيك` | `jsonspec.operations.check` | دالة |
| `جسونسبيك_وبيراتيونس_ريبلاك` | `jsonspec.operations.replace` | دالة |
| `جسونسبيك_وبيراتيونس_موف` | `jsonspec.operations.move` | دالة |
| `جسونسبيك_وبيراتيونس_يكسيبتيونس_خطأ` | `jsonspec.operations.exceptions.Error` | دالة |
| `جسونسبيك_وبيراتيونس_يكسيبتيونس_نونيكسيستينت_تارجيت` | `jsonspec.operations.exceptions.NonexistentTarget` | دالة |

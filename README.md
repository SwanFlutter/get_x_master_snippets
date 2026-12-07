<img width="700" height="200" alt="icon_readme" src="https://github.com/user-attachments/assets/1d97f1e7-a4d7-459c-8267-3f77c70a20e1" />

[![Star on GitHub](https://img.shields.io/github/stars/SwanFlutter/get_x_master_snippets.svg?style=flat&logo=github&colorB=deeppink&label=stars)](https://github.com/SwanFlutter/get_x_master_snippets)

# GetX Master Snippets

Snippets, right-click wrap commands and code actions for [GetX Master](https://pub.dev/packages/get_x_master) Flutter development.

Type a prefix in a `.dart` file, press `Tab`, and a complete class, widget or function is generated with placeholders you can jump through.

> Start a complete functional project without writing boilerplate by hand.

#### Download the extension on the [Marketplace](https://marketplace.visualstudio.com/items?itemName=sajjadkarimi.get-x-master-snippets)

## Requirements

```yaml
dependencies:
  flutter:
    sdk: flutter
  get_x_master: ^1.0.0
  material_ui: <latest>   # snippets import package:material_ui/material_ui.dart
```

- VS Code `^1.2.0` (see `engines` in `package.json`)
- Snippets are enabled for the `dart` language and activate in workspaces containing `pubspec.yaml`.

## Installation

- **Marketplace:** search for *GetX Master Snippets* or open the [listing](https://marketplace.visualstudio.com/items?itemName=sajjadkarimi.get-x-master-snippets).
- **VSIX (offline):** run
  ```bash
  code --install-extension get-x-master-snippets-1.0.7.vsix
  ```
  or use **Extensions → ... → Install from VSIX...**. See [INSTALL.md](INSTALL.md) for the full guide.

## Wrap commands

Select a widget in a Dart file, open the Command Palette (or right-click) and run:

| Command | Wraps the selection in |
| --- | --- |
| `Wrap with GetX` | `GetX<Controller>(...)` |
| `Wrap with GetBuilder` | `GetBuilder<Controller>(...)` |
| `Wrap with Obx` | `Obx(() => ...)` |
| `Wrap with ObxValue` | `ObxValue(...)` |
| `Wrap with MultiObx` | `MultiObx(observables: [...], ...)` |
| `Wrap with GetBuilderObs` | `GetBuilderObs<Controller>(...)` |
| `Wrap with GetAsyncBuilder.stream` | `GetAsyncBuilder<T>.stream(...)` |
| `Wrap with GetAsyncBuilder.future` | `GetAsyncBuilder<T>.future(...)` |

A code-action lamp is also registered for `*.dart` files.

> The legacy `alt+x`, `alt+g` and `alt+o` shortcuts are deprecated: they now show a notice pointing to the code-action lamp.

## Snippet catalog

Prefixes are case-sensitive. `${1:...}`-style placeholders can be navigated with `Tab`.

### App, pages and controllers

| Prefix | Generates |
| --- | --- |
| `getxmastermain` | `main.dart` with `GetMaterialApp` |
| `getxmasterpage` | `GetView<Controller>` page |
| `getxmasterpagestatemixin` | Page with `State` mixin |
| `getxmasterpagevoid` | Stateless page |
| `getxmastercontroller` | `GetXController` class |
| `getxmastercontrollervoid` | Minimal controller |
| `getxmastercontrollerstatemixin` | Controller with state mixin |
| `getxmastercontrollerwithSingleGetTickerProviderMixin` | Controller with ticker provider |
| `getxmastercontrollerlifecycle` | Controller with lifecycle methods |
| `getxmastercontrollerfull` | Controller with reactive state, getters/setters and lifecycle |
| `getxmastersplashpage` | Splash page |

### Models, services and dependency injection

| Prefix | Generates |
| --- | --- |
| `getxmastermodel` | Model with `fromJson` / `toJson` |
| `getxmasterrxmodel` | Reactive model with `fromJson` / `toJson` |
| `getxmasterrepository` | Repository class |
| `getxmasterprovider` | Provider class (http) |
| `getxmasterproviderdio` | Provider class (Dio) |
| `getxmasterservice` | Service class |
| `getxmasterbinding` | `Bindings` class |
| `getxmastertheme` | `ThemeData` |
| `getxmasterput` | `Get.put(...)` |
| `getxmasterfind` | `Get.find(...)` |
| `getxmasterlazyPut` | `Get.lazyPut(...)` |
| `getxmastersmartLazyPut` | Smart `lazyPut` |
| `getxmastersmartPut` | Smart `put` |
| `getxmastersmartPutIf` | Conditional smart `put` |
| `getxmasterlazyManage` | Lazy dependency management |
| `getxmastergetter` | Static getter via `Get.smartFind<T>()` |

### Routes

| Prefix | Generates |
| --- | --- |
| `getxmasterpagesroutes` | `GetPage` list / pages file |
| `getxmasterpageroute` | Single `GetPage` |
| `getxmasterroutes` | Route constants class |
| `getxmasterroute` | Single route constant |
| `getxmasterargs` | `Get.arguments` |
| `getxmastertoNamed` | `Get.toNamed(...)` |
| `getxmasteroffNamed` | `Get.offNamed(...)` |
| `getxmasteroffAllNamed` | `Get.offAllNamed(...)` |
| `getxmasterto` | `Get.to(...)` |
| `getxmasteroff` | `Get.off(...)` |
| `getxmasteroffAll` | `Get.offAll(...)` |

### Observables and state

| Prefix | Generates |
| --- | --- |
| `getxmasterfinal` | Observable `final` variable |
| `getxmasterfinal_` | Private observable `final` variable |
| `getxmasterget` | Getter |
| `getxmasterget_` | Private getter |
| `getxmasterset` | Setter |
| `getxmasterset_` | Private setter |
| `getxmasterrx` | `Rx<T>` |
| `getxmasterrxlist` | `RxList<T>` |
| `getxmasterbool` | `RxBool` |
| `getxmasterdouble` | `RxDouble` |
| `getxmasterint` | `RxInt` |
| `getxmasterupdate` | `update()` |
| `getxmasterupdateids` | `update(['id'])` |

### Widgets

| Prefix | Generates |
| --- | --- |
| `getxmasterx` | `GetX<Controller>` widget |
| `getxmasterobx` | `Obx(() => ...)` |
| `getxmasterobxvalue` | `ObxValue(...)` |
| `getxmasterobxvalue2` | `ObxValue(...)` (variant) |
| `getxmastermultiObx` | `MultiObx(...)` |
| `getxmastergetbuilder` | `GetBuilder<Controller>` |
| `getxmastergetbuilderobs` | `GetBuilderObs<Controller>` |
| `getxmastervaluebuilder` | `ValueBuilder(...)` |
| `getxmasterasyncstream` | `GetAsyncBuilder.stream` with `onEmpty`, `onError` (retry) and `onSuccess` |
| `getxmasterasyncfuture` | `GetAsyncBuilder.future` with `onSuccess` |
| `getxmasterlist` | Reactive `ListView` |
| `getxmasterlistdismissible` | `ListView` with `Dismissible` items |

### UI helpers and reusable widgets

| Prefix | Generates |
| --- | --- |
| `getxmasterbutton` | Button widget |
| `getxmasterbuttonwidget` | Reusable `Container` button |
| `getxmasterfab` | `FloatingActionButton` |
| `getxmasterfabwidget` | Reusable FAB |
| `getxmasterformwidget` | Custom form widget |
| `getxmastermywidget` | Custom widget |
| `getxmastersnackbar` | `Get.snackbar(...)` |
| `getxmasterdialog` | `Get.dialog(...)` |
| `getxmasterdefaultdialog` | `Get.defaultDialog(...)` |
| `getxmasterbottomsheet` | `Get.bottomSheet(...)` |

### Lifecycle and workers

| Prefix | Generates |
| --- | --- |
| `onInit` | `@override onInit()` with `super.onInit()` |
| `onReady` | `@override onReady()` |
| `onClose` | `@override onClose()` |
| `onDelete` | `@override onDelete()` |
| `getxmasterlifecycle` | `onInit` + `onReady` + `onClose` |
| `getxmasterworkerever` | `ever()` |
| `getxmasterworkeronce` | `once()` |
| `getxmasterworkerdebounce` | `debounce()` |
| `getxmasterworkerinterval` | `interval()` |
| `getxmasterworkers` | All four workers |

### GetXStorage

| Prefix | Generates |
| --- | --- |
| `getxmasterXStorageInit` | Storage initialization |
| `getxmasterXStorageInstance` | Storage instance |
| `getxmasterXStorageWrite` | Write value |
| `getxmasterXStorageRead` | Read value |
| `getxmasterXStorageWriteList` | Write list |
| `getxmasterXStorageReadList` | Read list |
| `getxmasterXStorageHasData` | Has data |
| `getxmasterXStorageRemove` | Remove key |
| `getxmasterXStorageErase` | Erase container |
| `getxmasterXStorageListen` | Listen |
| `getxmasterXStorageListenKey` | Listen to key |
| `getxmasterXStorageChangeValue` | Change value |
| `getxmasterXStorageWriteIfNull` | Write if null |
| `getxmasterXStorageCustomContainer` | Custom container |

### Firebase

| Prefix | Generates |
| --- | --- |
| `getxmasterfirebaseInstance` | Firebase instance |
| `getxmasterfirebaseAuthState` | Auth state stream |
| `getxmasterfirebaseLoginAnonymous` | Anonymous login |
| `getxmasterfirebaseRegistrationEmailAndPassword` | Register with e-mail |
| `getxmasterfirebaseLoginEmailAndPassword` | Login with e-mail |
| `getxmasterfirebaseVerifyExistsEmail` | Verify e-mail exists |
| `getxmasterfirebaseSendEmailVerification` | Send verification e-mail |
| `getxmasterfirebaseEmailVerification` | Check e-mail verification |
| `getxmasterfirebaseSignOut` | Sign out |
| `getxmasterfirebaseCurrentUser` | Current user |
| `getxmasterfirebaseDeleteUser` | Delete user |
| `getxmasterfirebaseReauthenticateUser` | Reauthenticate |
| `getxmasterfirebaseLoginSocialGoogle` | Google login |
| `getxmasterfirebaseLoginSocialFacebook` | Facebook login |
| `getxmasterfirebaseLoginSocialApple` | Apple login |
| `getxmasterfirebaseLoginSocialTwitter` | Twitter login |
| `getxmasterfirebaseLoginSocialGithub` | GitHub login |

## Tips

- Import errors can appear until all files are created; import the generated files and the GetX Master package to resolve them.
- When a snippet has several placeholders, press `Tab` to jump to the next one.
- See [CHANGELOG.md](CHANGELOG.md) for what changed in each release.

**Enjoy!**

To revert an update, you want to take a previous update and move it to the top of the update tree. You do that with `republish`. Run `eas update:republish --branch <preview|release>` and you'll get an interactive list of updates:

```
❯ eas update:republish --branch preview
? Load more update groups? › - Use arrow-keys. Return to submit.
❯   [Nov 08 17:04 by floatplane, runtimeVersion: exposdk:49.0.0] Republish "5f07e09f41330fbd0830c15fa97a35283c4552d4" - group: 71899199-adb5-4acd-9398-249ad8baa0ed
    [Nov 08 16:38 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] 00048944abc4bf37846818fd746bda69eb8b9a6c
    [Nov 07 15:39 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] 5f07e09f41330fbd0830c15fa97a35283c4552d4
    [Nov 07 13:46 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] 540d05251527d2192791200733a8482ffc3465da
    [Nov 07 11:44 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] ddc903abb9fab6463c393aab9848ba4a14070b7d
    [Nov 07 08:05 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] 0440c7c421c5be3b9525366a4020508e9d25cd05
    [Nov 06 13:14 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] de2c116a56c1a6f19016c557c5bc17c53afd6d48
    [Nov 03 15:20 by steve.kuznetsov, runtimeVersion: exposdk:49.0.0] b6e93132cf55f34e58d8d0701ecab1d78c2af0dd
    [Nov 02 17:07 by floatplane, runtimeVersion: exposdk:49.0.0] update log levels
  ↓ [Nov 02 16:46 by floatplane, runtimeVersion: exposdk:49.0.0] fix comment
```
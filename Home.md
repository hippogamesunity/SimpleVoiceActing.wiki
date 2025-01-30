Welcome to the Simple Voice Acting wiki!

### Quick start
1. At first, you need to get `Invoice Number`. Visit https://assetstore.unity.com/orders, find `Simple Voice Acting` in `Order History` and copy `Invoice Number`. It should look like `IN000000000000`.
2. Return to Unity and find `VoiceActingManager` (ScriptableObject) inside the asset folder root. Paste your `Invoice Number`.

### How to use
1. Find `VoiceActingManager` (ScriptableObejct) inside the asset folder (or create a new instance)
2. Paste your `Invoice Number`
3. Add a new locale in `Locales` (or use `English`)
4. Set `Language`
5. Add new tasks to `Tasks` (you can also add tasks via code)
6. Set `Scheduled` to `True` for tasks you want to execute
7. Press `Run scheduled`

### Limits
* 256 chars per task
* 100.000 chars per month

### Script reference
You can make a reference to `VoiceActingEditor` (ScriptableObject) in your MonoBehaviour script or load it with `AssetDatabase.LoadAssetAtPath`. Then you can programmatically manage tasks. Don't forget to call `EditorUtility.SetDirty` after making any changes.

| Method | Arguments | Description |
| :--- | :--- | :--- |
| GetAudioClip | `string` taskId, `SystemLanguage` language | Returns text as `AudioClip` for the given task ID and language. |
| GetText| `string` taskId, `SystemLanguage` language | Returns text as `string` for the given task ID and language. |

### Limited warranty
We guarantee that our AI backend will be active for 6 months after making your purchase. The period may be extended for unlimited times in case of good asset sales.

### Support
* [Discord](https://discord.gg/4ht2AhW)
* hippogamesunity@gmail.com

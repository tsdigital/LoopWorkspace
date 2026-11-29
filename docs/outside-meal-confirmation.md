# Outside Meal Confirmation

`patches/outside_meal_confirmation.patch` adds a confirmation step for meals logged in other apps,
such as MyFitnessPal, so carbs don't have to be typed in twice.

## How it works

1. You log a meal in MyFitnessPal (or another app that writes carbs to Apple Health).
2. About a minute later, Loop sends a notification such as
   **"MyFitnessPal: 45 g carbs. Lunch at 12:30 PM. Not added to Loop yet. Tap to review and add it."**
3. Tapping it opens Loop's normal carb entry screen, pre-filled with the grams, time and meal name.
   Adjust anything, pick an absorption speed, then save. The usual bolus recommendation follows.
4. Swiping the notification away tells Loop to ignore that meal.

Outside carbs are **never** added to Loop on their own. Only an entry you save on the carb entry
screen affects dosing, and it's a normal Loop entry you can edit or delete later.

### Details

- Several items logged to the same meal within about a minute arrive as one notification.
- Food added to a meal after you reviewed it arrives as "X g more carbs".
  If the other app rewrites a meal without changing its total, you don't get notified again.
- A meal logged ahead of time is offered when its start time arrives.
- Meals that started more than 6 hours ago are ignored, as are meals logged before the feature was installed.
- Entries Loop writes itself are always ignored.

## Setup

1. Build Loop as usual with the Browser Build. The workflow applies everything in `patches/` automatically.
2. After updating, open Loop. iOS asks for permission to **read Carbohydrates** from Apple Health. Allow it.
3. In MyFitnessPal, connect Apple Health and allow it to write **Carbohydrates** (Nutrition).
4. Make sure Loop notifications are allowed in iOS Settings.

To turn the feature off, delete `patches/outside_meal_confirmation.patch` and rebuild.

## Limitations

- If you lower or delete a meal in the other app after confirming it, Loop's entry is not changed.
  Edit it in Loop.
- After you confirm, Loop also writes its own carb entry to Apple Health, so Apple Health's daily carb
  total may count the meal twice. MyFitnessPal's own totals are unaffected.
- The feature turns itself off if Loop is built with `OBSERVE_HEALTH_KIT_CARB_SAMPLES_FROM_OTHER_APPS_ENABLED`,
  since outside carbs would then already be counted.
- The patch targets the Loop version pinned in this workspace. If a future Loop update changes the same
  lines, the build's "Customize Loop" step fails until the patch is regenerated.

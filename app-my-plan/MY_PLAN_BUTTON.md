# Tara app — "My Plan" button in the chat header

Requested by Shaurya. Approved: **green button with a food-plate icon** (plate + fork + knife).

Live mock (tap My Plan, then ← to come back): https://rohanverma028-maker.github.io/tara-web-onboarding/app-my-plan/

![Chat header with My Plan](header.png)

## What to build

- On the chat screen header, add a **My Plan** button directly **left of the call button**.
- Tap → opens the existing **Your Plan** screen (`navigation.navigate('Plan')`). No change to `PlanScreen.tsx`.
- **Always shown**, for every user. The Plan screen already handles "Building your plan" and "Plan not ready yet".
- **Keep** "Your Plan" in the ☰ menu as well.
- Analytics event on tap: `chat_my_plan_tapped`.

## Look (uses existing `C` tokens from `src/components/ui.tsx`)

| | value |
|---|---|
| Size | height 40, radius 10 (same as call button), horizontal padding 10 |
| Background | `C.primaryLight` (#f0fdf4) |
| Border | 1px `#bbf7d0` |
| Icon | new image `assets/tara/my-plan-plate.png` (+ `@2x`, `@3x`), 20 × 20, green `#16a34a` line plate with fork and knife |
| Label | "My Plan", 13, `Inter-SemiBold`, `C.primaryDark` (#006b2c) |
| Gap | icon ↔ label 6; My Plan ↔ call button 8 (`headerRight` gap 4 → 8) |

The icon is a PNG because the app has no `react-native-svg`, and no built-in icon set has a plate with fork and knife. The source SVG is `plate.svg` in this folder.

The loading-skeleton header gets an empty placeholder of the same size, so the header does not jump when chat loads.

Fits on all phone widths down to 320px (iPhone SE 1st gen); nothing overlaps.

## Code change

Four files, made against `origin/main` at `7e37b12`. `git apply --check` passes and it adds no new TypeScript errors.

- `src/screens/main/ChatScreen.tsx` (+29 / −2)
- `assets/tara/my-plan-plate.png`, `my-plan-plate@2x.png`, `my-plan-plate@3x.png` (new)

Apply with (the patch includes the three images):

```bash
git apply my-plan-button.patch
```

The images need a new app build or OTA that bundles assets; the JS change alone will not show the icon.

`ChatScreen.tsx` part of the patch:

```diff
@@ -336,6 +336,7 @@
 const CHAT_DOODLE = require('../../../assets/chat-doodle-bg.png');
+const MY_PLAN_PLATE = require('../../../assets/tara/my-plan-plate.png');
 
@@ -1977,6 +1978,11 @@
   // ── Menu actions ─────────────────────────────────────────────────────────
+  const openMyPlan = () => {
+    track('chat_my_plan_tapped');
+    navigation.navigate('Plan');
+  };
+
   const handleMenuAction = (action: 'profile' | 'plan' | 'sources' | 'help' | 'logout') => {
@@ -2309,7 +2315,10 @@   (loading skeleton header)
           </View>
-          <View style={s.callOutlineBtn} />
+          <View style={s.headerRight}>
+            <View style={[s.planBtn, s.planBtnPlaceholder]} />
+            <View style={s.callOutlineBtn} />
+          </View>
         </View>
@@ -2344,6 +2353,15 @@   (real header)
         <View style={s.headerRight}>
+          <TouchableOpacity
+            style={s.planBtn}
+            onPress={openMyPlan}
+            activeOpacity={0.7}
+            accessibilityLabel="My Plan"
+          >
+            <Image source={MY_PLAN_PLATE} style={s.planBtnIcon} />
+            <Text style={s.planBtnText}>My Plan</Text>
+          </TouchableOpacity>
           <TouchableOpacity
             style={s.callOutlineBtn}
@@ -2802,7 +2820,7 @@
-  headerRight: { flexDirection: 'row', alignItems: 'center', gap: 4 },
+  headerRight: { flexDirection: 'row', alignItems: 'center', gap: 8 },
@@ -2812,6 +2830,15 @@
     alignItems: 'center', justifyContent: 'center',
   },
+  planBtn: {
+    flexDirection: 'row', alignItems: 'center', gap: 6,
+    height: 40, borderRadius: 10, paddingHorizontal: 10,
+    backgroundColor: C.primaryLight,
+    borderWidth: 1, borderColor: '#bbf7d0',
+  },
+  planBtnPlaceholder: { width: 94 },
+  planBtnIcon: { width: 20, height: 20 },
+  planBtnText: { fontSize: 13, fontFamily: 'Inter-SemiBold', color: C.primaryDark },
```

## Test

1. Open chat → My Plan with the green plate icon shows left of the call button.
2. Tap My Plan → Your Plan screen opens; ← returns to chat.
3. User without a plan yet → Plan screen shows "Plan not ready yet" / "Building your plan".
4. ☰ menu → "Your Plan" still works.
5. Small Android (360 wide): "Tara / online" and My Plan do not overlap; icon is sharp (not blurry).

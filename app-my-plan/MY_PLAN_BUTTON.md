# Tara app — "My Plan" button in the chat header

Requested by Shaurya. Approved look: **B · Green**.

Live mock (tap My Plan, then ← to come back): https://rohanverma028-maker.github.io/tara-web-onboarding/app-my-plan/?v=b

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
| Size | height 40, radius 10 (same as call button), horizontal padding 12 |
| Background | `C.primaryLight` (#f0fdf4) |
| Border | 1px `#bbf7d0` |
| Icon | Ionicons `document-text-outline`, 18, `C.primary` (#16a34a) |
| Label | "My Plan", 13, `Inter-SemiBold`, `C.primaryDark` (#006b2c) |
| Gap | icon ↔ label 6; My Plan ↔ call button 8 (`headerRight` gap 4 → 8) |

The loading-skeleton header gets an empty placeholder of the same size, so the header does not jump when chat loads.

Fits on all phone widths down to 320px (iPhone SE 1st gen); nothing overlaps.

## Code change

One file: `src/screens/main/ChatScreen.tsx` (+27 / −2). Made against `origin/main` at `7e37b12`. `git apply --check` passes and it adds no new TypeScript errors.

Apply with:

```bash
git apply my-plan-button.patch
```

Patch (same as `my-plan-button.patch`):

```diff
--- a/src/screens/main/ChatScreen.tsx
+++ b/src/screens/main/ChatScreen.tsx
@@ -1977,6 +1977,11 @@
   sendPhotoRef.current = sendPhoto;
 
   // ── Menu actions ─────────────────────────────────────────────────────────
+  const openMyPlan = () => {
+    track('chat_my_plan_tapped');
+    navigation.navigate('Plan');
+  };
+
   const handleMenuAction = (action: 'profile' | 'plan' | 'sources' | 'help' | 'logout') => {
     setMenuVisible(false);
     if (action === 'profile') navigation.navigate('Profile');
@@ -2309,7 +2314,10 @@
               </View>
             </View>
           </View>
-          <View style={s.callOutlineBtn} />
+          <View style={s.headerRight}>
+            <View style={[s.planBtn, s.planBtnPlaceholder]} />
+            <View style={s.callOutlineBtn} />
+          </View>
         </View>
         <View style={{ flex: 1, alignItems: 'center', justifyContent: 'center', backgroundColor: C.chatBg }}>
           <ActivityIndicator color={C.primary} />
@@ -2345,6 +2353,15 @@
         </View>
         <View style={s.headerRight}>
           <TouchableOpacity
+            style={s.planBtn}
+            onPress={openMyPlan}
+            activeOpacity={0.7}
+            accessibilityLabel="My Plan"
+          >
+            <Ionicons name="document-text-outline" size={18} color={C.primary} />
+            <Text style={s.planBtnText}>My Plan</Text>
+          </TouchableOpacity>
+          <TouchableOpacity
             style={s.callOutlineBtn}
             onPress={() => startCall()}
             activeOpacity={0.7}
@@ -2802,7 +2819,7 @@
     elevation: 2,
   },
   headerLeft:  { flexDirection: 'row', alignItems: 'center', gap: 10 },
-  headerRight: { flexDirection: 'row', alignItems: 'center', gap: 4 },
+  headerRight: { flexDirection: 'row', alignItems: 'center', gap: 8 },
   iconBtn: {
     width: 40, height: 40, borderRadius: 20,
     alignItems: 'center', justifyContent: 'center',
@@ -2811,7 +2828,15 @@
     width: 40, height: 40, borderRadius: 10,
     borderWidth: 1, borderColor: '#e5e7eb',
     alignItems: 'center', justifyContent: 'center',
+  },
+  planBtn: {
+    flexDirection: 'row', alignItems: 'center', gap: 6,
+    height: 40, borderRadius: 10, paddingHorizontal: 12,
+    backgroundColor: C.primaryLight,
+    borderWidth: 1, borderColor: '#bbf7d0',
   },
+  planBtnPlaceholder: { width: 96 },
+  planBtnText: { fontSize: 13, fontFamily: 'Inter-SemiBold', color: C.primaryDark },
 
   // Dropdown menu
   menuBackdrop: { flex: 1 },
```

## Test

1. Open chat → My Plan shows left of the call button, light green.
2. Tap My Plan → Your Plan screen opens; ← returns to chat.
3. User without a plan yet → Plan screen shows "Plan not ready yet" / "Building your plan".
4. ☰ menu → "Your Plan" still works.
5. Check on a small Android (360 wide) that "Tara / online" and My Plan do not overlap.

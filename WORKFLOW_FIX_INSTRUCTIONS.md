# Workflow repair instructions

The file `.github/workflows/personal.yml` on branch `personal-build` currently contains a broken block: the step "Fix NanoGramAiInit final-variable compile error" was pasted INSIDE the "Apply security patches" step (between the ExteraConfig and AyuConstants sed commands), with wrong indentation. GitHub cannot parse it, so runs fail instantly with no steps.

## How to fix (2 minutes)

1. Open: https://github.com/mabetatj/nanogram-v1/edit/personal-build/.github/workflows/personal.yml
2. DELETE these lines (they are inside the "Apply security patches" run block, right after the line `grep -q 'getBoolean("checkUpdatesOnLaunch", false)' "$F"`):

```
                - name: Fix NanoGramAiInit final-variable compile error
        run: |
          F="TMessagesProj/src/main/java/nanogram/ai/NanoGramAiInit.java"
          sed -i 's|fragmentView.getViewTreeObserver().addOnPreDrawListener|final View fv = fragmentView;\n            fragmentView.getViewTreeObserver().addOnPreDrawListener|' "$F"
          sed -i 's|syncRow((ViewGroup) fragmentView, host, list);|syncRow((ViewGroup) fv, host, list);|' "$F"
          grep -q 'final View fv = fragmentView;' "$F" || { echo 'final-alias patch did not apply' >&2; exit 1; }
          grep -q 'syncRow((ViewGroup) fv, host, list);' "$F" || { echo 'syncRow patch did not apply' >&2; exit 1; }
```

3. INSERT the same block as a SEPARATE STEP right after the "Apply security patches" step (after the line `grep -q 'APP_DISPLAY_NAME = "NanoGram"' "$F"`, before `- name: Prepare NanoGram AI`), with correct indentation (6 spaces before `- name:`):

```yaml
      - name: Fix NanoGramAiInit final-variable compile error
        run: |
          F="TMessagesProj/src/main/java/nanogram/ai/NanoGramAiInit.java"
          sed -i 's|fragmentView.getViewTreeObserver().addOnPreDrawListener|final View fv = fragmentView;\n            fragmentView.getViewTreeObserver().addOnPreDrawListener|' "$F"
          sed -i 's|syncRow((ViewGroup) fragmentView, host, list);|syncRow((ViewGroup) fv, host, list);|' "$F"
          grep -q 'final View fv = fragmentView;' "$F" || { echo 'final-alias patch did not apply' >&2; exit 1; }
          grep -q 'syncRow((ViewGroup) fv, host, list);' "$F" || { echo 'syncRow patch did not apply' >&2; exit 1; }
```

4. Commit changes -> "Commit directly to the personal-build branch" -> the green button.

The push automatically starts run #4.

## Verification

- The line `- name: Fix NanoGramAiInit...` must be at the SAME indentation level as `- name: Prepare ccache` and `- name: Collect APK`.
- If it looks "sunken" deeper, the indentation is wrong.

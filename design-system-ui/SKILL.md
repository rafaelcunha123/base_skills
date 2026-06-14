# Design System UI Skill

## Purpose

Ensure frontend UI work uses the local shadcn/TweakCN design system before custom components are considered.

## When to Use

Use this skill when:
- adding or modifying frontend UI
- choosing controls for forms, filters, modals, tables, tabs, menus, cards, or toolbars
- replacing native inputs/selects/checkboxes with design-system components
- adding icon actions or responsive layouts

Do not use this skill for backend-only work or documentation-only work.

## Inputs Needed

- Target page or component path.
- User-facing behavior requested.
- Existing local UI components relevant to the interaction.

## Workflow

1. Inspect `frontend/components.json`.
2. Inspect `frontend/src/components/ui`.
3. Search existing usage in nearby modules before designing a new pattern.
4. Prefer existing local components:
   - `Button`
   - `Dialog`
   - `DropdownMenu`
   - `Tabs`
   - `Table`
   - `Card`
   - `Badge`
   - `ScrollArea`
   - `SearchableSelectField`
   - `MultiSelectComboboxField`
5. Consult shadcn/TweakCN registry/docs for missing primitives before custom code.
6. Use `lucide-react` icons for icon buttons.
7. Create a custom primitive only when explicitly requested or no suitable local/registry option fits; document why.

## Outputs

- A UI approach that names the local or registry components to use.
- A note explaining any custom UI primitive, if one is truly needed.

## Validation

- Relevant frontend tests pass.
- Frontend build passes when the change is broad or layout-sensitive.
- UI text does not overflow at expected responsive breakpoints.
- Changed files pass the mojibake scan.

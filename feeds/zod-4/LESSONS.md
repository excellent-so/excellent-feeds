# Zod 4: what changed from 3

The Zod 3 to Zod 4 breaking changes that coding agents still get wrong: error params, top-level string formats, object helpers, records, enums and ZodError.

1. **Customize errors with the single { error: ... } param, a string or a function returning a string, instead of { message: ... }.** Zod 4.0 deprecates the message param in favour of error.  
   Stale: `.min(1, { message:`, `.max(255, { message:`, `.email({ message:`, `.regex(/^[a-z]+$/, { message:`, `.length(1, { message:`. Source: https://zod.dev/v4/changelog
2. **Replace required_error and invalid_type_error with error: (issue) => issue.input === undefined ? 'required text' : 'wrong type text'.** Zod 4.0 drops required_error and invalid_type_error; they are no longer recognised params.  
   Stale: `required_error:`, `invalid_type_error:`, `required_error :`, `invalid_type_error :`. Source: https://zod.dev/v4/changelog
3. **Use the error param, a function that returns a plain string or undefined, instead of errorMap returning { message }.** Zod 4.0 renames errorMap to error; error functions return a string and undefined defers to the next map.  
   Stale: `errorMap:`, `{ errorMap:`, `errorMap: (issue`, `errorMap: (iss`. Source: https://zod.dev/v4/changelog
4. **Validate emails with the top-level z.email() rather than z.string().email().** Zod 4.0 moves string formats to top-level schemas; the method form is deprecated.  
   Stale: `.string().email(`. Source: https://zod.dev/v4/changelog
5. **Use top-level z.uuid(), z.url(), z.emoji(), z.nanoid(), z.cuid2(), z.ulid(), z.base64() instead of the z.string().<format>() methods.** Zod 4.0 moves string formats to the top-level z namespace and deprecates the methods.  
   Stale: `.string().uuid(`, `.string().url(`, `.string().emoji(`, `.string().nanoid(`, `.string().cuid2(`. Source: https://zod.dev/v4/changelog
6. **Use z.iso.datetime(), z.iso.date(), z.iso.time() and z.iso.duration() instead of z.string().datetime() and friends.** Zod 4.0 moves the ISO string formats under z.iso and deprecates the string methods.  
   Stale: `.string().datetime(`, `.string().date(`, `.string().time(`, `.string().duration(`. Source: https://zod.dev/v4/changelog
7. **Use z.ipv4() and z.ipv6() (z.union to accept both), and z.cidrv4() and z.cidrv6(), instead of z.string().ip() or .cidr().** Zod 4.0 drops z.string().ip() and z.string().cidr(); the calls no longer exist.  
   Stale: `.string().ip(`, `.string().cidr(`. Source: https://zod.dev/v4/changelog
8. **Combine object schemas with a.extend(b.shape), or spread both .shape values into a new z.object({...}), instead of a.merge(b).** Zod 4.0 deprecates .merge() in favour of .extend() and shape spreading, which avoids strictness ambiguity.  
   Stale: `.merge(`. Source: https://zod.dev/v4/changelog
9. **Create strict objects with z.strictObject({...}) rather than z.object({...}).strict().** Zod 4.0 deprecates .strict() as legacy in favour of the top-level z.strictObject().  
   Stale: `).strict()`. Source: https://zod.dev/v4/changelog
10. **Create pass-through objects with z.looseObject({...}) rather than z.object({...}).passthrough().** Zod 4.0 deprecates .passthrough() as legacy in favour of z.looseObject().  
   Stale: `.passthrough()`. Source: https://zod.dev/v4/changelog
11. **Delete .nonstrict() calls and avoid .strip(); plain z.object() already strips unknown keys, and z.object(A.shape) turns a strict object back to normal.** Zod 4.0 removes .nonstrict() and deprecates .strip().  
   Stale: `.nonstrict()`, `.strip()`. Source: https://zod.dev/v4/changelog
12. **Stop using .deepPartial(); it is removed with no replacement, so call .partial() on the nested schemas you need instead.** Zod 4.0 removes .deepPartial(), calling it throws.  
   Stale: `.deepPartial(`. Source: https://zod.dev/v4/changelog
13. **Give z.record() two arguments, a key schema and a value schema, as in z.record(z.string(), z.number()).** Zod 4.0 drops the single-argument form of z.record().  
   Stale: `z.record(z.string())`, `z.record(z.number())`, `z.record(z.any())`, `z.record(z.unknown())`, `z.record(z.boolean())`. Source: https://zod.dev/v4/changelog
14. **Pass the native enum straight to z.enum(Color) instead of z.nativeEnum(Color).** Zod 4.0 deprecates z.nativeEnum(); z.enum() now accepts enum-like input.  
   Stale: `z.nativeEnum(`. Source: https://zod.dev/v4/changelog
15. **Read enum members from the .enum property, such as Schema.enum.Red; the .Enum and .Values aliases are gone.** Zod 4.0 removes the redundant .Enum and .Values accessors on enum schemas.  
   Stale: `.Enum.`, `.Values.`. Source: https://zod.dev/v4/changelog
16. **Read validation problems from err.issues, never err.errors.** Zod 4.0 removes the .errors alias of ZodError.issues; it is undefined.  
   Stale: `error.errors`, `err.errors`, `e.errors`, `.error.errors`. Source: https://zod.dev/v4/changelog
17. **Format errors with the top-level z.treeifyError(err) instead of err.format() or err.flatten().** Zod 4.0 deprecates ZodError.format() and .flatten() in favour of z.treeifyError().  
   Stale: `error.flatten(`, `error.format(`, `err.flatten(`, `err.format(`, `result.error.format(`. Source: https://zod.dev/v4/changelog
18. **Drop ZodError.formErrors; it is removed, so use z.treeifyError(err) or read err.issues.** Zod 4.0 removes the undocumented .formErrors alias of .flatten().  
   Stale: `.formErrors`. Source: https://zod.dev/v4/changelog
19. **Push new issues straight onto err.issues instead of calling err.addIssue() or err.addIssues().** Zod 4.0 deprecates ZodError.addIssue() and addIssues().  
   Stale: `error.addIssue(`, `err.addIssue(`, `.addIssues(`. Source: https://zod.dev/v4/changelog
20. **Define validated functions with z.function({ input: [...], output: ... }) then call .implement(fn), not z.function().args(...).returns(...).** Zod 4.0 turns z.function() into a factory with input and output options; .args() and .returns() are gone.  
   Stale: `z.function().args(`, `z.function().returns(`, `z.function().implement(`. Source: https://zod.dev/v4/changelog
21. **Do not wrap values in z.promise(); await the value first, then parse the result with the plain schema.** Zod 4.0 deprecates z.promise().  
   Stale: `z.promise(`. Source: https://zod.dev/v4/changelog
22. **Write z.string().optional() and z.number().optional() in place of z.ostring() and z.onumber().** Zod 4.0 removes the z.ostring(), z.onumber() and z.oboolean() shorthands.  
   Stale: `z.ostring(`, `z.onumber(`, `z.oboolean(`. Source: https://zod.dev/v4/changelog
23. **Use z.ZodType in generics instead of z.ZodTypeAny; the Def type parameter is gone.** Zod 4.0 removes ZodTypeAny and the second generic of ZodType.  
   Stale: `z.ZodTypeAny`, `ZodTypeDef`. Source: https://zod.dev/v4/changelog
24. **Reach schema internals through ._zod.def, not ._def.** Zod 4.0 moves the ._def property to ._zod.def.  
   Stale: `._def.`, `schema._def`. Source: https://zod.dev/v4/changelog
25. **Use z.array(x).min(1) for non-empty arrays, or z.tuple([x], x) when you need the [T, ...T[]] type; .nonempty() no longer narrows.** Zod 4.0 makes .nonempty() identical to .min(1), so the inferred type is plain T[].  
   Stale: `.nonempty()`. Source: https://zod.dev/v4/changelog
26. **Do not read ctx.path inside refine or superRefine callbacks; it is removed, so build the path from the issue you add.** Zod 4.0 drops ctx.path from refinement context.  
   Stale: `ctx.path`. Source: https://zod.dev/v4/changelog
27. **Give every z.coerce field a .default() when its key may be missing; a missing key now fails instead of coercing undefined.** Zod 4.0 makes a missing key on a z.coerce field an error.  
   Stale: none. Source: https://zod.dev/v4/changelog
28. **Call the top-level factory such as z.string() rather than a static ZodString.create() style method.** Zod 4.0 removes the static .create() factories from Zod classes.  
   Stale: `ZodString.create(`, `ZodObject.create(`, `ZodNumber.create(`, `ZodArray.create(`. Source: https://zod.dev/v4/changelog
29. **Catch a plain Error, not a ZodError issue, for incompatible z.intersection() results; invalid_intersection_types no longer exists.** Zod 4.0 throws a regular Error on unmergeable intersections.  
   Stale: `invalid_intersection_types`. Source: https://zod.dev/v4/changelog
30. **Use z.int() for integers rather than z.number().int(); z.number().int() now rejects values beyond the safe integer range.** Zod 4.0 narrows .int() to safe integers and recommends z.int().  
   Stale: `z.number().int()`. Source: https://zod.dev/v4/changelog

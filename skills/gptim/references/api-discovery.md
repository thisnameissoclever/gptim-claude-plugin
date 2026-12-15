# Resolve ServiceNow API questions

Use this reference when corpus search leaves an application programming interface (API) question unresolved, or when the user wants to inspect a server object or link to instance records.

## Use live documentation

Use the `api_name`, `method_name`, and `scope` arguments of `search_api_docs` for a specific class, method, or application scope. If the outcome is `no_relevant_source`, search the official ServiceNow documentation for the exact class or method when the answer still needs it. Open the matching page, check its signature and scope, and cite the page that supports the answer. An `inventory_only` result means the corpus entry omits method signatures, so verify methods against official documentation before using them.

Read the surrounding heading when interpreting feature tables. For example, the JavaScript engine feature table distinguishes support for an object method from support for calling that method on a primitive value. Keep syntax preferences separate from API checks: server code defaults to ECMAScript 5 (ES5) with stated exceptions, and client code uses modern JavaScript.

## Inspect server objects

Read an accessible Script Include when it defines a class. For an object whose implementation has no Script Include record, consult official documentation and inspect a safely available object in a non-production instance when needed.

Run exploratory scripts only in a non-production instance and in the relevant application scope, using the Scripts - Background sandbox option when available. Avoid constructing unfamiliar classes just to inspect them, and avoid undocumented Java reflection calls.

```javascript
var inspectionTarget = gs;
var memberNames = [];
var memberLimit = 200;
for (var memberName in inspectionTarget) {
    memberNames.push(memberName);
    if (memberNames.length >= memberLimit) {
        break;
    }
}
memberNames.sort();
gs.info('Enumerable members (limit ' + memberLimit + '): ' + memberNames.join(', '));
```

Treat enumerated names as discovery candidates rather than complete method lists or verified signatures.

## Connect instance records to the answer

GPTim Server searches its hosted ServiceNow knowledge and API reference corpora without connecting directly to your instance. When an instance address, table, and record `sys_id` are verified, link directly to `https://<instance>/<table>.do?sys_id=<sys_id>`, or generate links in server scripts with `GlideRecord.getLink()` (available in both global and scoped APIs).

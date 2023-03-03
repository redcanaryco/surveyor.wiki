Nuances and common questions when using VMware Carbon Black Enterprise EDR

## Contents

- [Contents](#contents)
- [How are queries built?](#how-are-queries-built)
- [Is there a rate limit?](#is-there-a-rate-limit)

## How are queries built?

Surveyor builds queries to fit the format
```
<INSERT_YOUR_QUERY_PARAMETERS> AND <INSERT_FILTERS>
```

So when using the `--query` parameter or the `query` field in a definition file, you need to format your query to fill in the `<INSERT_YOUR_PARAMETERS>` section.

That is followed by the `<INSERT_FILTERS>` section which is populated if you use the `--hostname`, `--username`, or time filter parameters.

## Is there a rate limit?

Yes, details on VMware Carbon Black Enterprise EDR's rate limit can be found here: https://developer.carbonblack.com/reference/carbon-black-cloud/rate-limiting/
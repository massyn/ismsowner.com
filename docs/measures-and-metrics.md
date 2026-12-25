# Measures and Metrics

You've done your [risk assessment](risk-assessment.md) and listed the controls you want. Now you need to monitor them.

## Control and measure

A control is an action or process that lowers the likelihood or impact of a risk. For example: _All users must change their passwords every year._

A measure (or metric) tells you whether the control is doing what you designed it to do. It's a [KPI](https://en.wikipedia.org/wiki/Performance_indicator): a score, percentage or number.

For the password example, if you use Microsoft Active Directory, this command lists the users whose password is more than 365 days old:

```cmd
dsquery user -stalepwd 365 -o upn -limit 0
```

## Collect good data

Every dashboard needs data, and the data has to be:

* **Reliable**: collection copes with failures and errors, and recovers.
* **Timely**: if the metric should update daily, collection runs daily.
* **Credible**: people trust the process, and it doesn't raise false positives.
* **Relevant**: each audience sees the data that applies to them.

Metrics drive behaviour. Someone will look at the number and act on it. If it's wrong, your team will stop taking ownership of it.

## Use percentages and aim for 100%

The list of expired passwords is what the remediation team needs. As the control owner, it doesn't tell you much.

I write every metric as a percentage, where 0% is bad and 100% is best. _Users with expired passwords_ could mean a count, and it isn't obvious which direction is good. _Percentage of users with valid passwords_ is clear.

To calculate it you also need the total number of accounts:

```cmd
dsquery user -o upn -limit 0
```

With `E` expired accounts out of `T` in total, the metric is `(T - E) / T x 100`. Decide whether disabled and service accounts belong in the count, and apply the same rule to both numbers.

## Record it

If you measure daily, record daily. ISO 27001 requires you to show continual improvement, and a graph of results over time builds confidence in your control.

## Act on the gaps

Whether you record in Excel by hand or in a database automatically, you have to show you're acting on the gaps. Every issue the metric reports needs a remediation action, and you need evidence that it happened and that there's a plan to improve.

## Decide how much data to keep

Some sources produce a lot of data. ISO 27001 doesn't say how much to keep, so be practical. If a daily extract of a large Active Directory adds up to gigabytes of storage, keep at least the latest extract to support your remediation work.

Also record the summary figures:

* the percentage
* the total number of objects
* the number of valid objects
* the date and time of collection

These take very little space, so you can keep them much longer.

## Build your dashboard

With the data collected, build a dashboard that suits your organisation. Review it often in your ISMS meetings. Celebrate the measures that hit their targets, challenge the ones that don't, and record the actions so you can prove you take them seriously.

### Sample dashboard

|**Measure**|**Jan**|**Feb**|**Mar**|**Apr**|**May**|**Jun**|**Jul**|**Aug**|**Sep**|**Oct**|**Nov**|**Dec**|
|--|--|--|--|--|--|--|--|--|--|--|--|--|
|**A.8.7 - Protection against malware**|80%|81%|83%|84%|85%||||||||
|**A.8.13 - Information backup**|100%|100%|98%|97%|100%||||||||

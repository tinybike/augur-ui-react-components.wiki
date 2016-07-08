- Each key of the `selectors` object should map to a single selector file in augur, and a single assertion file in aurc

- always export a single final assertion at the top of the assertion file: `export default function (positionsSummary) {...`

- do *not* export multiple assertions, bad:
```
module.exports = {
    step1,
    step2,
    step3,
    step4,
    step5
};
```

- there could be helper functions within an assertion file, but they should not be exported:

```
export default function (positionsMarkets) {
	assert.isDefined(positionsMarkets, `positionsMarkets isn't defined`);
	assert.isArray(positionsMarkets, `positionsMarkets isn't an array`);

	positionsMarkets.forEach(function(positionMarket) { assertPositionMarket(positionMarket) });
}

function assertPositionMarket(positionMarket) {
	assert.isString(positionMarket.id, `id isn't a string`);
	assert.isString(positionMarket.description, `description isn't a string`);

	positionMarket.outcomes.forEach(function(outcome) { assertOutcome(outcome) });
}

function assertOutcome(outcome) {
	assert.isNumber(outcome.id, `id isn't a number`);
	assert.isString(outcome.name, `name isn't a string`);
	assertFormattedNumber(outcome.lastPrice);
	assertPosition(outcome.position);
}

function assertPosition(position) {
	assertFormattedNumber(position.numPositions);
	assertFormattedNumber(position.qtyShares);
	assertFormattedNumber(position.purchasePrice);
	assertFormattedNumber(position.totalValue);
	assertFormattedNumber(position.totalCost);
	assertFormattedNumber(position.shareChange);
	assertFormattedNumber(position.gainPercent);
	assertFormattedNumber(position.netChange);
}
```

- use `describe` and `it` effectively:

```
export default function (actual, label = 'Formatted number') {
	describe(label, () => {
		describe('value', () => {
			it('should exist', () => {
				assert.isDefined(actual.value, `'value' isn't defined`);
			});

			it('should be a number', () => {
				assert.isNumber(actual.value, `'value' isn't a number`);
			});
		});
	});
}
```
- use es6: `import { assert } from 'chai';`, `export default function`

- use only lower case file names separate by a dash: `create-market-form` instead of `createMarketForm`

- do not include a comment with an example shape, these will go out of date and become misleading

- do not use `actual` as input param, instead use a more descriptive term: `markets`, `positions`, etc., i.e. `export default function (markets) {...`
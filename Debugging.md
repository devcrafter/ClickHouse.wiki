Getting Decimal128 value of left argument in multiplication in `DB::FunctionBinaryArithmetic<DB::MultiplyImpl, DB::NameMultiply, true, true, false>::executeImpl2()`
```
p ((DB::ColumnDecimal<DB::Decimal<wide::integer<128ul, int> > >&)(*((*(DB::ColumnConst*)left_argument.column.px).data.value).px)).data[0]
```
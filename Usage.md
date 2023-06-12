In the following example, we have calculated the sum of the amount column of the invoices at the end of **each day** in the period of **one week ago until now**.

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use MohammadZarifiyan\LaravelChart\Traits\HasChart;

class Invoice extends Model
{
    use HasChart;

    protected $fillable = [
        'amount',
    ];

    protected $casts = [
        'amount' => 'integer',
    ];
}
```

```php
<?php

use App\Models\Invoice;
use Carbon\CarbonInterval;
use Illuminate\Support\Carbon;
use Illuminate\Database\Eloquent\Builder;

$time_separator_column = 'created_at'; // 
$start_time = Carbon::now()
    ->subDays(6)
    ->startOfDay();
$total_days = 7;
$interval = CarbonInterval::day(); // Because we want to get the total amount for each day
$closure = fn (Builder $builder) => $builder->sum('amount'); // Gets the value for each chart column

$output = Invoice::exportForChart($time_separator_column, $total_days, $start_time, $interval, $closure);

// Output will be something like this:
[
    2,  // Sum amount, 6 days ago (all day)
    50, // Sum amount, 5 days ago (all day)
    49, // Sum amount, 4 days ago (all day)
    85, // Sum amount, 3 days ago (all day)
    140,// Sum amount, 2 days ago (all day)
    110,// Sum amount, 1 days ago (all day)
    80, // Sum amount, today (till now)
]
```
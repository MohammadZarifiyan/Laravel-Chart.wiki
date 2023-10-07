Welcome to the Laravel-Chart wiki!

With this library, you can output Eloquent data in your Laravel program and use it in your charts.

## Installation
To install package, just run the following command in the root of your project:
```shell
composer require mohammad-zarifiyan/laravel-chart
```
Then add `MohammadZarifiyan\LaravelChart\Traits\HasChart` trait in your Model.


## Usage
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

    public function payment()
        return $this->belongsTo(Payment::class);
    }
}
```

```php
<?php

use App\Models\Invoice;
use Carbon\CarbonInterval;
use Carbon\CarbonPeriod;
use Illuminate\Database\Eloquent\Builder;

$created_at_column = 'created_at';
$start = now()->subDays(6)->startOfDay();
$end = now();
$interval = CarbonInterval::day();
$period = CarbonPeriod::start($start)
    ->setEndDate($end)
    ->setDateInterval($interval);

$closure = fn (Builder $builder) => $builder->sum('amount'); // Gets the value for each chart column

$output = Invoice::exportForChart($created_at_column, $period, $closure);
```
Above code output will be something like this:
```php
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
You can also filter the table information based on a column in the relation. In the example below, we get the sum of the invoices amount based on their **payment time**.
```php
<?php

use App\Models\Invoice;
use Carbon\CarbonInterval;
use Carbon\CarbonPeriod;
use Illuminate\Database\Eloquent\Builder;

$start = now()->subDays(6)->startOfDay();
$end = now();
$interval = CarbonInterval::day();
$period = CarbonPeriod::start($start)
    ->setEndDate($end)
    ->setDateInterval($interval);
$condition = function (Builder $builder, CarbonPeriod $period) {
    $builder->whereRelation('payment', fn (Builder $builder) => $builder->whereBetween('paid_at', $period));
};
$closure = fn (Builder $builder) => $builder->sum('amount'); // Gets the value for each chart column

$output_for_chart = Invoice::exportForChart($condition, $period, $closure);
```

---
name: Filament Nepali Datetime
author_username: rohanadhikari
github: rohanAdhikari1/filament-nepali-datetime
packagist: rohanadhikari/filament-nepali-datetime
tags: ["laravel", "filament", "nepali date", "bikram sambat"]
---

A [Filament](https://filamentphp.com/) plugin that adds Nepali date (Bikram Sambat) support to form, table and infolist components, with date, datetime and clock time pickers.

## Installation

```bash
composer require rohanadhikari/filament-nepali-datetime
```

Use the picker in your Filament form:

```php
use RohanAdhikari\FilamentNepaliDatetime\NepaliDatePicker;
use RohanAdhikari\NepaliDate\NepaliDate;

NepaliDatePicker::make('dob')
    ->label('Date of Birth (BS)')
    ->locale(NepaliDate::NEPALI)
    ->maxDate(NepaliDate::now());
```

Display a stored BS date in a table:

```php
use Filament\Tables\Columns\TextColumn;

TextColumn::make('dob')
    ->nepaliDate(locale: 'np');
```

View the full documentation on [GitHub](https://github.com/rohanAdhikari1/filament-nepali-datetime).

<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=ruby-pairs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# ruby-pairs

[![CI](https://github.com/hexlet-components/ruby-pairs/actions/workflows/ci.yml/badge.svg)](https://github.com/hexlet-components/ruby-pairs/actions/workflows/ci.yml)
[![Check](https://github.com/hexlet-components/ruby-pairs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/ruby-pairs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=ruby-pairs), образовательного проекта.

## Install

```bash
gem install hexlet-pairs
```

## Usage example

```ruby
require 'pairs'

pair = Pairs.cons(3, 5)

puts Pairs.pair?(pair) # => true

puts Pairs.car(pair) # => 3
puts Pairs.cdr(pair) # => 5

puts Pairs.to_string(pair) # => '(3, 5)'
```

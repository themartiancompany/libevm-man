..
   SPDX-License-Identifier: AGPL-3.0-or-later

   -------------------------------------------------------
   Copyright © 2024, 2025, 2026
               Pellegrino Prevete

   All rights reserved
   -------------------------------------------------------

   This program is free software: you can redistribute it
   and/or modify it under the terms of the
   GNU Affero General Public License as published by
   the Free Software Foundation, either version 3 of the
   License, or (at your option) any later version.

   This program is distributed in the hope that it will
   be useful, but WITHOUT ANY WARRANTY; without even the
   implied warranty of MERCHANTABILITY or FITNESS FOR A
   PARTICULAR PURPOSE.
   See the GNU Affero General Public License
   for more details.

   You should have received a copy of the
   GNU Affero General Public License
   along with this program.
   If not, see <https://www.gnu.org/licenses/>.

.. role:: man(strong)
.. role:: command(strong)
.. role:: subcommand(strong)

==========================
libevm-requirements
==========================

----------------------------------------------------------------
Checks libevm requirements
----------------------------------------------------------------
:Version: libevm-requirements |version|
:Manual section: 1

Synopsis
========

:command:`libevm-requirements` *[options]*


Description
===========

Determines whether the LibEVM library is correctly setup.


Options
============

-h, --help

  Displays help.


-c, --color

  Enable color output.


-v, --verbose

  Enable verbose output.


Bugs
====

https://github.com/themartiancompany/libevm/-/issues


Copyright
=========

Copyright Pellegrino Prevete. AGPL-3.0.


See also
========

:man:`libevm`

  LibEVM library manual page.

:man:`evm-contract-call`

  EVM Toolchain contract caller, used to interact
  with the contracts.

:man:`evm-wallet`

  Default wallet used in pair with the LibEVM.

.. include:: variables.rst

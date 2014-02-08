The `-a` / `--auto-correct` option makes RuboCop correct a number of offences automatically. A number of cops already support this feature, but more remain to be implemented.

# Current status

A division of cops into categories based on the revision
```
commit 6c571166e87ca487a17e491fb06fc0aba5ebc128
Merge: 4d3af31 e47e9ac
Author: Bozhidar Batsov <bozhidar@batsov.com>
Date:   Sat Feb 8 09:26:56 2014 +0200
```

## Planned to support auto-correct and listed in [#743](https://github.com/bbatsov/rubocop/issues/743)
* BlockAlignment
* IndentationConsistency
* IndentationWidth
* Lambda

## Should support auto-correct
* Loop
* CaseIndentation
* ClassMethods
* CommentAnnotation
* DotPosition
* EmptyLinesAroundAccessModifier
* EndOfLine
* EvenOdd
* FavorJoin
* FavorSprintf
* FavorUnlessOverNegatedIf
* FavorUntilOverNegatedWhile
* For
* IfUnlessModifier
* IfWithSemicolon
* MultilineIfThen
* NilComparison
* Not
* OneLineConditional
* RaiseArgs
* RedundantException
* RegexpLiteral
* SymbolArray
* Tab
* TrailingComma
* VariableInterpolation
* WhileUntilModifier

## Would affect other files if auto-corrected
* ConstantName
* MethodName
* PredicateName

## Too difficult to get right
* Debugger
* EndAlignment
* ParenthesesAsGroupedExpression
* UnreachableCode
* UselessAssignment
* UselessComparison
* UselessSetterCall

## Impossible
* AsciiComments
* AsciiIdentifiers
* BeginBlock
* BlockNesting
* ClassAndModuleCamelCase
* CaseEquality
* ClassLength
* CyclomaticComplexity
* Documentation
* EndBlock
* Eval
* HandleExceptions
* HasAndBelongsToMany
* LineLength
* LiteralInCondition
* MethodLength
* ParameterLists
* RescueException

## Not yet decided
### Type 'Lint'
* AmbiguousOperator
* AmbiguousRegexpLiteral
* AssignmentInCondition
* ConditionPosition
* ElseLayout
* EmptyEnsure
* EndInMethod
* EnsureReturn
* InvalidCharacterLiteral
* ShadowingOuterLocalVariable
* UselessElseWithoutRescue
* Void

### Type 'Rails' (5)
* DefaultScope
* Output
* ReadAttribute
* Validation

### Type 'Style'
* AccessorMethodName
* BlockComments
* ClassVars
* Encoding
* FlipFlop
* GlobalVars
* MethodCalledOnDoEndBlock
* ModuleFunction
* MultilineBlockChain
* MultilineTernaryOperator
* NestedTernaryOperator
* OpMethod
* RedundantBegin
* RescueModifier
* SingleLineBlockParams
* TrivialAccessors
* UnlessElse
* VariableName

## Already support auto-correct
* AccessModifierIndentation
* Alias
* AlignArray
* AlignHash
* AlignParameters
* AndOr
* Attr
* Blocks
* BracesAroundHashParameters
* CharacterLiteral
* CollectionMethods
* ColonMethodCall
* DefWithParentheses
* EmptyLineBetweenDefs
* EmptyLines
* EmptyLinesAroundBody
* EmptyLiteral
* FinalNewline
* HashMethods
* HashSyntax
* LambdaCall
* LeadingCommentSpace
* MethodCallParentheses
* MethodDefParentheses
* NumericLiterals
* ParenthesesAroundCondition
* PerlBackrefs
* Proc
* RedundantReturn
* RedundantSelf
* Semicolon
* SignalException
* SingleLineMethods
* SpaceAfterColon
* SpaceAfterComma
* SpaceAfterControlKeyword
* SpaceAfterMethodName
* SpaceAfterNot
* SpaceAfterSemicolon
* SpaceAroundBlockBraces
* SpaceAroundEqualsInParameterDefault
* SpaceAroundOperators
* SpaceBeforeModifierKeyword
* SpaceInsideBrackets
* SpaceInsideHashLiteralBraces
* SpaceInsideParens
* SpecialGlobalVars
* StringLiterals
* TrailingBlankLines
* TrailingWhitespace
* WhenThen
* WhileUntilDo
* WordArray

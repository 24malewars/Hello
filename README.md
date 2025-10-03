# Hello
My first ever repository
@extends('layouts.app')

@section('content')
<h3>Add New Todo</h3>
<form action="{{ route('todos.store') }}" method="POST">
    @csrf
    <input type="text" name="description" placeholder="Todo description" required>
    <input type="date" name="due_date" required>
    <button type="submit">Add</button>
</form>

<hr>

<h3>My Todos</h3>
@foreach($todos as $todo)
<article>
    <header>
        <small>Due: {{$todo['due_date']}}</small>
    </header>
    <div style="display: flex; justify-content: space-between; align-items: center;">
        <h3>{{$todo['description']}}</h3>
        @php
            $color = $todo['is_completed'] ? 'green' : 'red';
            $status = $todo['is_completed'] ? 'Completed' : 'Pending';
        @endphp
        <span class="badge" style="background-color: {{$color}}; color: white; padding: 0.25rem 0.5rem; border-radius: 0.25rem;">
            {{$status}}
        </span>
    </div>

    <div style="margin-top: 0.5rem;">
        {{-- Mark Completed --}}
        @if(!$todo['is_completed'])
            <a href="{{ route('todos.complete', $todo['id']) }}">Mark Completed</a> |
        @endif

        {{-- Edit --}}
        <a href="{{ route('todos.edit', $todo['id']) }}">Edit</a> |

        {{-- Delete --}}
        <form action="{{ route('todos.destroy', $todo['id']) }}" method="POST" style="display:inline;">
            @csrf
            @method('DELETE')
            <button type="submit" style="background:none; border:none; color:red; cursor:pointer;">
                Delete
            </button>
        </form>
    </div>
</article>
<hr>
@endforeach

{{-- DUE TODAY SECTION --}}
<h3>Due Today</h3>
@php
    $today = \Carbon\Carbon::today()->format('Y-m-d');
    $dueToday = $todos->filter(fn($todo) => $todo['due_date'] == $today);
@endphp

@if($dueToday->count() > 0)
    @foreach($dueToday as $todo)
        <article>
            <header>
                <small>Due: {{$todo['due_date']}}</small>
            </header>
            <h4>{{$todo['description']}}</h4>
        </article>
        <hr>
    @endforeach
@else
    <p>No todos due today </p>
@endif
@endsection
